---
name: "Supermemory"
genre: "rag"
url: "https://github.com/supermemoryai/supermemory"
repo: "supermemoryai/supermemory"
license: "MIT"
stars: 32338
language: "TypeScript"
created: "2024-02-27"
updated: "2026-12-28"
forks: 2848
open_issues: 104
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 216451
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/naka_1717/status/2130633979137028122"]
fetched_at: "2026-12-28T16:54:38.288785+00:00"
---

# Supermemory

## 出来ること

- 公式READMEでは、会話から事実や好みを抽出して記憶し、ユーザープロファイルを維持する機能、記憶と文書チャンクを検索する機能、Google Drive・Gmail・Notion・OneDrive・GitHubとの連携、PDF・画像・動画・コードの処理を案内している。Claude Code、Muse Code、Cursor、Codex、OpenCodeなど向けのプラグインとMCPサーバーも掲載。READMEは主要ベンチマークでの順位やRecall値も主張しているが、ここでは作者による説明として扱う。

## 目的・背景

- 会話をまたいでAIアシスタントがユーザーの好み、プロジェクト、過去の話題を参照できるようにするメモリ・コンテキスト基盤。

## 依存関係

- API quickstartではNode.js向けにnpm、Python向けにpipでSDKを導入し、SUPERMEMORY_API_KEYを読み込む例を掲載。MCP利用ではREADME記載のサーバーURLをクライアント設定に追加する。

## 実行条件

- READMEはAPI利用、対応AIクライアントのプラグイン/MCP利用、およびローカル実行の案内を掲載。API例はSUPERMEMORY_API_KEYを使用する。ローカル実行の詳細条件は、提供されたREADME本文の範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- APIを使う場合は `npm install supermemory` または `pip install supermemory` でSDKを導入し、SUPERMEMORY_API_KEYを設定してクライアントを初期化する。namespaceを指定して会話内容を追加し、profileまたはsearchで記憶を取得する。MCP利用の場合は `https://mcp.supermemory.ai/mcp` をクライアント設定に登録する。

## 変更履歴

- 2026-12-28: 初回登録
