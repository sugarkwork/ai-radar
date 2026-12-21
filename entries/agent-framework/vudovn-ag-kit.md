---
name: "AG Kit"
genre: "agent-framework"
url: "https://github.com/vudovn/ag-kit"
repo: "vudovn/ag-kit"
flags: ["unverified"]
risk_notes: "READMEは、Node.js 22以上をリポジトリのAntigravityツール要件としつつ、公開CLIはNode.js 18以上をサポートすると記載しています。Antigravity統合の実行条件とCLI単体の要件を区別してください。"
stars: 8263
forks: 1501
open_issues: 69
size_kb: 3308
language: "TypeScript"
created: "2026-01-14"
updated: "2026-10-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134582831880060979"]
fetched_at: "2026-12-21T03:30:51.958279+00:00"
---

# AG Kit

## 出来ること

- 公式READMEは、Antigravity向けにルール、スキル、専門エージェント、ワークフロー、永続メモリ、MCP設定支援、オーケストレーション、ネイティブ安全フックをまとめたツールキットと説明しています。README記載の構成はエージェント20、スキル47、ワークフロー13、ルール6です。3D環境生成などの効果はREADMEで確認できません。

## 目的・背景

- `.agents/`ワークスペースを導入し、Antigravityでエージェント関連の設定や手順を利用するためのキットです。READMEはAntigravityを本番サポート対象ランタイムとし、他ツールがMarkdown部品を読める場合でも、Antigravity外のランタイム動作は互換性保証の対象外としています。

## 依存関係

- README記載の要件は、リポジトリレベルのAntigravityツールにNode.js 22以上、検証ツールとユーティリティにPython 3.10以上、信頼済みGoogle Antigravityワークスペース、更新・レビュー・ロールバック用のGitです。公開CLIはNode.js 18以上をサポートすると別途記載されています。

## 実行条件

- READMEは、Antigravityを本番ランタイムとしてサポートするとしています。`.agents/`をAntigravityにインデックスさせる場合、プロジェクトの`.gitignore`に追加しないよう案内しています。MCP設定例には`YOUR_API_KEY`のプレースホルダーがあり、通常のDoctor実行では設定前に警告が出ると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトに導入するには`npx @vudovn/ag-kit init`を実行します。グローバル導入の場合は`npm install -g @vudovn/ag-kit`の後に`ag-kit init`を実行します。ワークスペース確認には`npm run check:agents`、`npm run check:antigravity`、`npm run test:antigravity`を案内しています。これらの手順はREADMEに記載されたもので、ここでは実機での動作を独立確認していません。

## 変更履歴

- 2026-12-21: 初回登録
