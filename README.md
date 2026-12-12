# Voice Meter Transcriber

マイクの音声をテキストに変換し、フレーズごとの音量(dB)を記録します。Svelte 5 + Vite。

## 使い方

```sh
npm install
npm run dev
```

表示された `http://localhost:5173` を Chrome で開き、「開始」を押してマイクを許可します。

## メモ

- 音声認識はブラウザの Web Speech API(`ja-JP`)を使っています。Chrome / Edge 推奨。
- 音量は dBFS(0 が最大、マイナスほど小さい)。マイクや OS の設定で値が変わります。
- マイクは `localhost` か HTTPS でしか使えません。
