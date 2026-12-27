---
name: "Voice Typing"
genre: "tts-audio"
url: "https://github.com/sk-guritech/voice-typing"
repo: "sk-guritech/voice-typing"
license: "MIT"
stars: 0
language: "Go"
created: "2026-11-22"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 75
size_kb: 1402
archived: false
flags: ["unverified"]
risk_notes: "README記載のモデル料金は2026年11月時点の確認値で、現在の料金は未確認。Linuxは仮想マイクと模擬応答での確認、Apple siliconはCIでの起動確認のみ。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GuriTech/status/2124777980304208031"]
fetched_at: "2026-12-27T09:56:52.564550+00:00"
---

# Voice Typing

## 出来ること

- SonioxまたはOpenAIの音声認識を使い、録音終了後に文字起こし結果を入力欄へ送る。Page Downで録音を開始し、もう一度押すと入力する。

## 目的・背景

- 音声を使ってテキスト入力するデスクトップアプリ。READMEでは、結果は録音終了後に出力されると説明されている。

## 依存関係

- 音声認識サービスのAPIキーが必要。Windows x64はWebView2 Runtime、Linux x64はGTK 3・WebKitGTK 4.1が必要。macOSは13以降。ソースからビルドする場合はGo 1.27.4を使用する。

## 実行条件

- Windows x64は.exeを起動。Linux x64は.tar.gzを展開して実行し、自動入力にはX11セッションが必要。Waylandでの自動入力は未対応。macOSはIntelまたはApple silicon向け配布物があり、macOS 13以降が必要。macOSでは音声入力にマイク権限、自動貼り付けにアクセシビリティ権限が必要。

対応言語: 文字起こしの対応自然言語はREADMEに明記なし。Soniox/OpenAIのどのモデルを選ぶかによる可能性があるが、READMEだけでは確定できない。（出典: https://github.com/sk-guritech/voice-typing）
日本語対応: READMEは日本語版READMEへのリンクを掲載しているが、これは文書の言語であり、音声認識の日本語対応を示す根拠にはならない。文字起こしの日本語対応はREADMEでは不明。（出典: https://github.com/sk-guritech/voice-typing）

## 最短手順

- 設定画面でSonioxまたはOpenAIを選択してAPIキーを保存する。入力先にカーソルを置き、Page Downを押して話し、もう一度Page Downを押す。結果は処理完了時にフォーカスされていた入力欄へ入る。

## 変更履歴

- 2026-12-27: 初回登録
