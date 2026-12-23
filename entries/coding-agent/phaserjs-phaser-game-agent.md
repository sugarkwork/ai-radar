---
name: "Phaser Game Agent"
genre: "coding-agent"
url: "https://github.com/phaserjs/phaser-game-agent"
flags: ["unverified"]
risk_notes: "投稿にあるV3の22専門ボット、アセット制作工程、共有機能の詳細は添付READMEでは確認できない。QoderとWindsurfの接続は公式READMEで実験的とされ、再起動後のツール読み込みは未確認。"
repo: "phaserjs/phaser-game-agent"
stars: 11
forks: 2
open_issues: 0
size_kb: 35
language: "JavaScript"
created: "2026-06-30"
updated: "2026-07-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133902599761932699"]
fetched_at: "2026-12-23T11:52:03.737681+00:00"
---

# Phaser Game Agent

## 出来ること

- 既存のコーディングCLIにPhaser Game AgentのMCP接続を設定する。公式READMEでは、アカウント照会、クレジット残高確認、ゲーム制作とプレビューをエージェントから依頼できると説明している。

## 目的・背景

- 利用者自身のコーディングエージェントの契約をモデル実行に使い、Phaserアカウントが所有するプライベートクラウドワークスペースに接続する。

## 依存関係

- 開発コードはNode.jsの組み込み機能のみを使用する。配布版のstdioブリッジはホスト型HTTP MCPへJSON-RPCを転送する。

## 実行条件

- Node.js/npm、Phaserアカウント、MCP対応クライアントが必要。stdioブリッジを使う場合、設定に保存されるbridge.mjsの絶対パスを安定させるため、READMEはグローバルインストールを推奨している。クレジットの料金はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx @phaserjs/game-agent` を実行し、CLIを選んでブラウザーでサインインする。
2. 対象CLIを再起動し、`Check my Phaser Game Agent account` と依頼する。
3. `use the Phaser Game Agent — open a project and build me a Breakout clone, then preview it.` と依頼する。
4. Codexなどのブリッジ利用時は `npm i -g @phaserjs/game-agent` で配置を固定し、`npx @phaserjs/game-agent setup --tool codex` で再設定する。

## 変更履歴

- 2026-12-23: 初回登録
