---
name: "Pixel Agents"
genre: "coding-agent"
url: "https://github.com/pixel-agents-hq/pixel-agents"
repo: "pixel-agents-hq/pixel-agents"
license: "MIT"
stars: 10765
language: "TypeScript"
created: "2026-02-08"
updated: "2026-12-14"
forks: 1829
open_issues: 119
commits_30d: 25
commit_cadence: "daily"
commits_90d: 41
size_kb: 7827
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは「Office assets」節の途中で終わっており、追加機能や条件は未確認。README記載の機能は作者の説明で、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123212157852512395"]
fetched_at: "2026-12-24T10:38:00.491744+00:00"
---

# Pixel Agents

## 出来ること

- Claude Codeのエージェント端末ごとにキャラクターを表示し、ファイル編集・検索・コマンド実行などの活動に応じてアニメーションする。サブエージェントやチームメイトも別キャラクターで表示。入力・権限待ちを吹き出し、ターン終了を任意の通知音で知らせる。残りコンテキストやプラン上限の表示にも対応。ブラウザーで動くStandalone CLIとVS Code拡張がある。

## 目的・背景

- 端末で動作するAIコーディングエージェントの活動を、小さなオフィスで働くピクセルアートのキャラクターとして見えるようにする。READMEでは、オフィスからエージェントを起動し、状態や残りコンテキストを確認できると説明している。

## 依存関係

- Claude Code CLIがインストール・設定済みであること。

## 実行条件

- Windows、Linux、macOS。VS Code拡張はVS Code 1.105.0以降。Standalone CLIはNode.js 20以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VS Code拡張はMarketplaceまたはOpen VSXから導入し、Pixel Agentsパネルを開いてDirectoriesから作業フォルダーを選ぶ。Standalone CLIは `npx pixel-agents` を実行し、表示されたローカルURLを開く。READMEはグローバル導入として `npm install --global pixel-agents` も案内している。

## 変更履歴

- 2026-12-24: 初回登録
