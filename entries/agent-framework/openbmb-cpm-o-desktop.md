---
name: "CPM-o Desktop"
genre: "agent-framework"
url: "https://github.com/OpenBMB/CPM-o-Desktop"
repo: "OpenBMB/CPM-o-Desktop"
license: "Apache-2.0"
stars: 18
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 103124
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「42.4 GiBから7.58 GiB」「P95 2.28秒から0.88秒」などの数値、およびAPI提供状況は、このリポジトリのREADMEでは確認できない。リポジトリはMiniCPM-o 5.5向けデスクトップエージェント基盤として説明されており、投稿のモデル性能・APIに関する主張の裏付けとは区別する。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2135877272599196108"]
fetched_at: "2026-12-24T01:52:15.177545+00:00"
---

# CPM-o Desktop

## 出来ること

- READMEでは、MiniCPM-o 5.5向けのオープンソース・デスクトップエージェント基盤として紹介されている。音声・動画・テキスト・イベントを扱う会話、バックグラウンドタスク、ツールやMCPの利用、ローカルエージェント接続、メモリ検索、権限管理などを説明している。これらはREADMEに記載された機能説明で、独立した実機検証結果ではない。

## 目的・背景

- READMEによると、非同期メッセージバスでリアルタイム会話とバックグラウンドのタスク実行を分け、タスク中も会話を続けたり割り込み・追加指示を送ったりできる構成を目指す。

## 依存関係

- ソース起動手順ではNode.js 22.23.3およびpnpm 11.7.0を使用するよう記載されている。

## 実行条件

- READMEは、リリースビルドに合わせるためNode.js 22.23.3とpnpm 11.7.0を指定している。macOS・Linuxの要件と実験的なWindows対応については別のプラットフォーム資料を参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース起動手順：
```sh
git clone https://github.com/OpenBMB/CPM-o-Desktop.git
cd CPM-o-Desktop
pnpm install
pnpm -r build
pnpm dev
```
開発サーバー起動前に初回ビルドを実行し、`dist/`内のcore packageを読み込めるようにする旨が記載されている。

## 変更履歴

- 2026-12-24: 初回登録
