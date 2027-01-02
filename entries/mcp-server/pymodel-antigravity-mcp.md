---
name: "Antigravity MCP"
genre: "mcp-server"
url: "https://github.com/PyModel/antigravity-mcp"
repo: "PyModel/antigravity-mcp"
license: "MIT"
stars: 177
language: "TypeScript"
created: "2026-08-13"
updated: "2026-12-31"
forks: 17
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17138
archived: false
flags: ["unverified"]
risk_notes: "モデルの利用可否はアカウント、提供元、地域、トライアル資格によって変わるとREADMEに記載されています。READMEのモデル・プラン表は2026-12-21時点の確認内容で、利用時は agy models または agy_status で確認が必要です。README記載の手順・機能は独立した実機検証をしていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TiagerBao/status/2139196848044974246"]
fetched_at: "2027-01-02T10:20:35.400402+00:00"
---

# Antigravity MCP

## 出来ること

- Pi、OpenCode、Codex、Claude Codeなど、ローカルのMCP stdioサーバーを起動できるクライアントからAntigravityモデルへ調査、コードレビュー、実装を委任できます。認証済みagy CLIを通して実行し、モデルIDの解決、会話セッションの保持、利用状況と部分失敗の報告、結果のサイズ制限に対応するとREADMEは説明しています。Claude CodeプラグインはMCPサーバーと委任スキルを登録し、/agyのライブモニターを利用可能にします。

## 目的・背景

- ホスト側のコーディングエージェントと作業フローを維持しながら、Antigravityモデルへ作業を委任するための独立開発の連携ツールです。モデルはアカウントのライブ在庫から選び、利用可能なモデルやプランはアカウント等の条件で変わるとREADMEに記載されています。

## 依存関係

- READMEで確認できる実行上の前提は、認証済みAntigravity CLI（agy）と、ローカルMCP stdioサーバーを起動できるクライアントです。Claude CodeプラグインのインストールにはClaude Codeが必要です。追加の依存パッケージや各クライアントの詳細条件は、提示されたREADME本文からは確認できません。

## 実行条件

- Claude Code内では /plugin install antigravity-mcp --marketplace PyModel/antigravity-mcp で導入できます。READMEによると、この一括導入はClaude Code 2.1.275以降に対応し、/agyモニターにはClaude Code 2.1.287以降、Desktop 2.1.286以降、またはVS Code 2.1.299以降が必要です。2.1.275〜2.1.286ではMCPツールとスキルを利用できますが、モニターは利用できません。モデル利用資格はアカウント等によって異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code内で `/plugin install antigravity-mcp --marketplace PyModel/antigravity-mcp` を実行します。導入後、Claude Codeで `/agy`（別名 `/antigravity`）を実行するとライブモニターを開けます。モデルを選ぶ前に `agy models` または `agy_status` でアカウントの利用可能モデルを確認します。

## 変更履歴

- 2027-01-02: 初回登録
