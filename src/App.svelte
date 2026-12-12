<script>
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;

  // 止めるべきエラーと、その説明
  const ERRORS = {
    'not-allowed': 'マイクの使用が許可されていません。アドレスバー左のアイコンから許可してください。',
    'service-not-allowed': 'このブラウザでは音声認識サービスが使えません。Google Chrome か Edge で開いてください。',
    network: '音声認識サーバーに接続できません。Brave・Opera・Chromium などは非対応です。Google Chrome か Edge で開いてください。',
    'audio-capture': 'マイクが見つかりません。マイクの接続と OS の入力設定を確認してください。',
    'language-not-supported': '日本語の音声認識に対応していないブラウザです。',
  };

  let running = $state(false);
  let measureVolume = $state(true);
  let status = $state('待機中');
  let interim = $state('');
  let currentDb = $state(null);
  let volNote = $state('');
  let rows = $state([]);
  let logs = $state([]);

  let rec = null;
  let stream = null;
  let actx = null;
  let analyser = null;
  let buf = null;
  let raf = 0;
  let acc = { sum: 0, n: 0, max: -Infinity };

  if (!SR) status = 'このブラウザは音声認識に未対応です(Google Chrome か Edge を使ってください)';
  else if (!window.isSecureContext)
    status = 'http://localhost か https で開いてください(IP アドレス指定だとマイクが使えません)';

  const fmt = (v) => (v == null ? '—' : v.toFixed(1));
  const now = () => {
    const d = new Date();
    return [d.getHours(), d.getMinutes(), d.getSeconds()].map((x) => String(x).padStart(2, '0')).join(':');
  };
  const log = (msg) => {
    logs.unshift(`${now()} ${msg}`);
    if (logs.length > 200) logs.length = 200;
  };

  async function startVolume() {
    try {
      const s = await navigator.mediaDevices.getUserMedia({ audio: true });
      if (!running) {
        // 待っている間に止められた
        s.getTracks().forEach((t) => t.stop());
        return;
      }
      stream = s;
      actx = new AudioContext();
      await actx.resume();
      analyser = actx.createAnalyser();
      analyser.fftSize = 2048;
      buf = new Float32Array(analyser.fftSize);
      actx.createMediaStreamSource(stream).connect(analyser);
      volNote = '';
      log('音量計測: 開始');
      tick();
    } catch (e) {
      volNote = '(音量を測れませんでした)';
      log('音量計測: 失敗 ' + (e?.name || e));
    }
  }

  function stopVolume() {
    cancelAnimationFrame(raf);
    stream?.getTracks().forEach((t) => t.stop());
    actx?.close();
    stream = actx = analyser = null;
    currentDb = null;
  }

  function tick() {
    if (!analyser) return;
    analyser.getFloatTimeDomainData(buf);
    let s = 0;
    for (const v of buf) s += v * v;
    const db = 20 * Math.log10(Math.sqrt(s / buf.length) || 1e-9);
    if (db > -70) {
      acc.sum += db;
      acc.n++;
      if (db > acc.max) acc.max = db;
    }
    currentDb = db;
    raf = requestAnimationFrame(tick);
  }

  function addRow(text) {
    text = text.trim();
    if (!text) return;
    rows.push({
      time: now(),
      text,
      avg: acc.n ? acc.sum / acc.n : null,
      max: acc.n ? acc.max : null,
    });
    acc = { sum: 0, n: 0, max: -Infinity };
    interim = '';
  }

  function start() {
    acc = { sum: 0, n: 0, max: -Infinity };
    rec = new SR();
    rec.lang = 'ja-JP';
    rec.continuous = true;
    rec.interimResults = true;

    let gotAudio = false;
    let emptyEnds = 0;
    let lastError = '';

    rec.onstart = () => {
      gotAudio = false;
      log('音声認識: 開始');
    };
    rec.onaudiostart = () => {
      gotAudio = true;
      emptyEnds = 0;
      log('音声認識: マイク入力あり');
      // 音声認識がマイクをつかんでから音量計測を始める(取り合い防止)
      if (measureVolume && !analyser && !stream) startVolume();
    };
    rec.onspeechstart = () => log('音声認識: 声を検出');
    rec.onresult = (e) => {
      let it = '';
      for (let i = e.resultIndex; i < e.results.length; i++) {
        const r = e.results[i];
        if (r.isFinal) {
          log('確定: ' + r[0].transcript);
          addRow(r[0].transcript);
        } else it += r[0].transcript;
      }
      interim = it;
    };
    rec.onerror = (e) => {
      lastError = e.error + (e.message ? ` (${e.message})` : '');
      log('エラー: ' + lastError);
      if (ERRORS[e.error]) {
        status = ERRORS[e.error];
        stop(false);
      }
    };
    // 無音などで自動終了したら少し待って再開する
    rec.onend = () => {
      log('音声認識: 終了' + (gotAudio ? '' : '(マイク入力なし)'));
      if (!running) return;
      if (!gotAudio && ++emptyEnds >= 3) {
        status =
          '音声認識がマイク音声を受け取れずに止まりました' +
          (lastError ? `(エラー: ${lastError})` : '') +
          '。他のアプリやタブがマイクを使っていないか、Windows の「設定 > プライバシー > マイク」でブラウザが許可されているか、' +
          'Chrome の設定で正しいマイクが選ばれているか確認してください。';
        stop(false);
        return;
      }
      setTimeout(() => {
        if (running && rec) {
          try {
            rec.start();
          } catch (err) {
            log('再開失敗: ' + (err?.message || err));
          }
        }
      }, 300);
    };

    try {
      rec.start();
    } catch (e) {
      status = '音声認識を開始できませんでした: ' + (e?.message || e);
      return;
    }
    running = true;
    status = '認識中…話してください';
  }

  function stop(resetStatus = true) {
    running = false;
    if (interim) addRow(interim); // 確定前の文字も残す
    if (rec) {
      rec.onend = null;
      try {
        rec.stop();
      } catch {}
      rec = null;
    }
    stopVolume();
    if (resetStatus) status = '待機中';
  }

  function toggle() {
    running ? stop() : start();
  }

  async function copyCsv() {
    const csv =
      '時刻,テキスト,平均dB,最大dB\n' +
      rows
        .map((r) => [r.time, '"' + r.text.replace(/"/g, '""') + '"', fmt(r.avg), fmt(r.max)].join(','))
        .join('\n');
    try {
      await navigator.clipboard.writeText(csv);
      status = 'コピーしました';
    } catch {
      status = 'コピーできませんでした';
    }
  }
</script>

<main>
  <h1>Voice Meter Transcriber</h1>

  <div class="bar">
    <button class="mic" onclick={toggle} disabled={!SR}>{running ? '停止' : '開始'}</button>
    <button onclick={copyCsv}>CSVをコピー</button>
    <button onclick={() => (rows = [])}>消去</button>
    <label><input type="checkbox" bind:checked={measureVolume} disabled={running} /> 音量も測る</label>
  </div>
  <p class="status">{status}</p>

  <div>音量: {fmt(currentDb)} dB <span class="note">{volNote}</span></div>

  <div class="transcript" aria-live="polite">
    {#if rows.length === 0 && !interim}
      <span class="placeholder">ここに読み取った文字が表示されます</span>
    {/if}
    {#each rows as r}<span>{r.text}</span>{' '}{/each}<span class="interim">{interim}</span>
  </div>

  <table>
    <thead>
      <tr><th>時刻</th><th>テキスト</th><th>平均dB</th><th>最大dB</th></tr>
    </thead>
    <tbody>
      {#each rows as r}
        <tr>
          <td class="n">{r.time}</td>
          <td>{r.text}</td>
          <td class="n">{fmt(r.avg)}</td>
          <td class="n">{fmt(r.max)}</td>
        </tr>
      {/each}
    </tbody>
  </table>

  <details open={logs.length > 0}>
    <summary>動作ログ(うまくいかないときはここを見てください)</summary>
    <pre>{logs.join('\n')}</pre>
  </details>
</main>

<style>
  :global(body) {
    margin: 0;
    font: 16px/1.6 system-ui, sans-serif;
    color-scheme: light dark;
  }
  main {
    max-width: 760px;
    margin: auto;
    padding: 24px 16px;
  }
  h1 {
    font-size: 28px;
    margin: 0 0 16px;
  }
  .bar {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
  }
  button {
    font: inherit;
    min-height: 44px;
    padding: 8px 18px;
    border-radius: 8px;
    border: 1px solid #ccc;
    cursor: pointer;
  }
  .mic {
    background: #d6334a;
    color: #fff;
    border: 0;
    font-weight: 700;
  }
  .status {
    font-weight: 700;
    margin: 10px 0;
  }
  .note {
    font-size: 14px;
    opacity: 0.75;
  }
  .transcript {
    margin: 12px 0;
    padding: 16px;
    min-height: 120px;
    border: 2px solid #8886;
    border-radius: 10px;
    font-size: 22px;
    line-height: 1.6;
    white-space: pre-wrap;
  }
  .interim {
    color: #d6334a;
  }
  .placeholder {
    opacity: 0.5;
    font-size: 16px;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 8px;
  }
  th,
  td {
    text-align: left;
    padding: 8px;
    border-bottom: 1px solid #8884;
    vertical-align: top;
  }
  th {
    font-size: 13px;
    opacity: 0.7;
  }
  .n {
    white-space: nowrap;
    font-variant-numeric: tabular-nums;
  }
  details {
    margin-top: 24px;
    font-size: 13px;
  }
  pre {
    white-space: pre-wrap;
    margin: 8px 0 0;
  }
</style>
