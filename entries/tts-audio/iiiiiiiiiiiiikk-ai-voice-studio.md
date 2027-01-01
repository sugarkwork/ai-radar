---
name: "AI Voice Studio"
genre: "tts-audio"
url: "https://github.com/iiiiiiiiiiiiiKK/ai-voice-studio"
repo: "iiiiiiiiiiiiiKK/ai-voice-studio"
license: "GPL-3.0"
stars: 8
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 15328
archived: false
flags: ["unverified"]
risk_notes: "Fish AudioやMiniMaxの利用条件・料金は各サービスのモデルやアカウント条件に依存します。READMEの記述は独立した動作確認ではありません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KKy2t/status/2137881009286983950"]
fetched_at: "2026-12-31T23:43:59.328926+00:00"
---

# AI Voice Studio

## 出来ること

- Fish Audio、MiniMax、自分で指定するOpenAI互換APIを使った音声生成、試聴、書き出しに対応。音声文字起こしでは音声・動画ファイルの読み込みまたはブラウザー録音を使い、TinyASR WASMでローカル認識する。READMEには簡体字・繁体字の選択、タイムスタンプ付き分割、SRT/TXT書き出しが記載されている。

## 目的・背景

- 音声生成と文字起こしをブラウザーで扱うオープンソースの音声制作ワークスペース。READMEによると、文字起こしの音声はサーバーへ送らず、モデルは初回ダウンロード後にキャッシュされ、以後オフライン利用できる。

## 依存関係

- 技術スタックとしてNext.js App Router、React、Fish Audio/MiniMax/OpenAI互換TTS API、TinyASR WebAssembly、IndexedDBを記載。TTS生成には利用するサービスのAPIキーが必要。

## 実行条件

- README記載のローカル起動手順は `npm install`、`npm run dev`。Vercelへのデプロイ手順も掲載されている。文字起こしモデルは初回約38MBのダウンロードが必要とREADMEに記載。

対応言語: 文字起こしは簡体字・繁体字を選択可能とREADMEに記載。その他の対応言語はREADMEから確認できない。（出典: https://github.com/iiiiiiiiiiiiiKK/ai-voice-studio）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オンライン利用はREADME記載のサイトを開き、Settingsで利用するTTSサービスのAPIキーを設定し、Createでサービスと音声を選んでテキストから生成する。文字起こしはTranscribeで音声・動画を選択するかブラウザー録音を使う。

## 変更履歴

- 2027-01-01: 初回登録
