---
name: "OpenPiano"
genre: "other"
url: "https://github.com/qiao/openpiano"
repo: "qiao/openpiano"
license: "MIT"
stars: 177
language: "TypeScript"
created: "2026-12-15"
updated: "2026-12-18"
forks: 26
open_issues: 5
commits_30d: 74
commit_cadence: "daily"
commits_90d: 74
size_kb: 301817
archived: false
flags: ["unverified"]
risk_notes: "READMEは内蔵音源にAccurate-Salamander Grand Piano V6.3の録音を使うと記載していますが、録音素材自体のライセンスや利用条件は提示されたREADMEでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2133087079961924023"]
fetched_at: "2026-12-26T04:33:32.340524+00:00"
---

# OpenPiano

## 出来ること

- Standard MIDI Fileを読み込み、ブラウザー上で3Dピアノの演奏を表示・再生します。READMEによると、内蔵のクラシック曲ライブラリ、ローカルでの動画書き出し、ブラウザー内WebMCPおよび外部MCPからの操作にも対応します。

## 目的・背景

- READMEは、譜面に沿った鍵盤・アクション・手指の動きを音声と同期して表示することを説明しています。MIDI処理、音声合成、動画書き出しはブラウザー内で行うとREADMEに記載されています。

## 依存関係

- ローカル開発にはNode.js 22.12以降、pnpm 10、WebGL 2対応ブラウザーが必要とREADMEに記載されています。

## 実行条件

- README記載の動作確認環境はNode.js 24.10、pnpm 10.8、Chromeです。外部MCP接続ではローカルのWebSocketブリッジを使う手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `pnpm install`、続けて `pnpm dev` を実行し、表示されたローカルURLを開きます。画面へ `.mid`、`.midi`、`.kar` ファイルをドロップするか、再生操作を行います。

## 変更履歴

- 2026-12-26: 初回登録
