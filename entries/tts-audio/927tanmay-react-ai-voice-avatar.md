---
name: "React AI Voice Avatar"
genre: "tts-audio"
url: "https://github.com/927tanmay/react-ai-voice-avatar"
flags: ["unverified"]
risk_notes: "READMEではベータ版とされ、Safari、Firefox、実機のiOS・Android、長時間利用などは未テストと記載。対応ブラウザや実用時の性能は利用環境で未確認。Whisper・Kokoro等のブラウザ実行や応答性能に関する説明は作者の記述であり、独立実測ではない。"
repo: "927tanmay/react-ai-voice-avatar"
stars: 24
forks: 5
open_issues: 8
size_kb: 21123
language: "TypeScript"
created: "2026-08-03"
updated: "2026-11-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/DesertCamelX/status/2132043096112382084"]
fetched_at: "2026-12-13T12:22:48.821117+00:00"
---

# React AI Voice Avatar

## 出来ること

- READMEによると、Reactアプリに音声入力、発話終了検出、応答のストリーミング音声合成、応答中の割り込みを追加できる。任意でリップシンク対応の3Dアバターも利用できる。作者はWhisperとKokoroをブラウザ内で動かせる構成も説明している。これらの機能・性能説明はREADMEの記述であり、独立実測ではない。

## 目的・背景

- 既存のチャットバックエンドに音声対話を加えるためのReact向けライブラリ。READMEでは、モデルや音声サービスを利用者側で選択し、APIキーをバックエンドに保持する設計を説明している。

## 依存関係

- READMEの例ではReactから `react-ai-voice-avatar/headless` の `useAiVoiceAvatar` を読み込む。音声認識・音声合成や会話モデルは差し替え可能で、独自の `onTranscribe`、`onSynthesize`、`onSubmit` を渡す方法が示されている。3Dアバターを使わない場合はheadlessサブパスを使うとREADMEに記載。

## 実行条件

- READMEではブラウザ上での実行を説明している。デモの初回訪問ではモデルを約590 MBダウンロードすると作者が記載。README記載のテスト状況は、macOS上のデスクトップChrome（Apple M4、WebGPU）での手動確認と、Linux上のHeadless ChromiumでのCIテスト。Safari、Firefox、実機のスマートフォン、長時間セッションなどは未テストとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install react-ai-voice-avatar` を実行する。
2. `react-ai-voice-avatar/headless` から `useAiVoiceAvatar` を読み込む。
3. `useAiVoiceAvatar({ onSubmit: text => fetch('/api/chat', { method: 'POST', body: text }).then(r => r.body) })` のように既存のチャットAPIを接続する。
4. ユーザー操作のクリックから `voice.startListening()` を呼び出す。マイク許可のプロンプトもこの操作時に表示されるとREADMEに記載。

## 変更履歴

- 2026-12-13: 初回登録
