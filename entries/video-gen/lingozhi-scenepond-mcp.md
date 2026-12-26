---
name: "Scenepond CLI, Agent Skills & Progressive MCP"
genre: "video-gen"
url: "https://github.com/lingozhi/scenepond-mcp"
flags: ["unverified"]
risk_notes: "投稿にある「参照画像を最大3枚固定」「20–45秒の動画」「ComfyUIノードとn8nテンプレート」「秒単位の料金・月額契約なし」は、添付READMEでは確認できません。料金やこれらの機能の有無・条件は不明です。"
repo: "lingozhi/scenepond-mcp"
stars: 0
forks: 1
open_issues: 1
size_kb: 173
language: "TypeScript"
created: "2026-12-11"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/k6qnbd/status/2132792611270234426"]
fetched_at: "2026-12-26T10:32:07.228032+00:00"
---

# Scenepond CLI, Agent Skills & Progressive MCP

## 出来ること

- READMEでは、Scenepond向けのAgent Skills、CLI、MCPサーバーを案内しています。CLIの例として、利用可能モデルとJSON Schemaの確認、dry-runによるリクエスト内容のプレビュー、画像・動画生成、タスク状態の確認が記載されています。README記載の機能説明であり、独立した動作検証はしていません。

## 目的・背景

- READMEは、エージェントからScenepondのマルチモーダル生成機能を使うためのCLI、Agent Skills、Progressive-Disclosure MCP Serverを紹介しています。

## 依存関係

- READMEの導入例はNode.js系の`npx`およびnpm CLIを使います。Python SDKについてはPython 3.9以上、zero-dependencyと記載されています。各利用方法に必要な追加依存関係の全容はREADMEだけでは確認できません。

## 実行条件

- README記載のCLI利用では`npm install -g scenepond`後に`scenepond auth login`を実行する手順があります。認証情報は`SCENEPOND_API_KEY`でも指定可能とされています。モデル・スキーマの確認とdry-runは認証不要、生成実行は認証が必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Agent Skillsを導入する例は`npx skills add lingozhi/scenepond-mcp`です。CLIでは`scenepond models`でモデルを確認し、`scenepond schema`でスキーマを確認、生成前に`--dry-run`でリクエストをプレビューしてから実行します。具体的なコマンド例はREADMEを参照してください。

## 変更履歴

- 2026-12-26: 初回登録
