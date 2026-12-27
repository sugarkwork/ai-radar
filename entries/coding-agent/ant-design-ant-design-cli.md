---
name: "Ant Design CLI"
genre: "coding-agent"
url: "https://github.com/ant-design/ant-design-cli"
repo: "ant-design/ant-design-cli"
license: "MIT"
stars: 279
language: "TypeScript"
created: "2026-03-16"
updated: "2026-12-25"
forks: 21
open_issues: 2
commits_30d: 28
commit_cadence: "daily"
commits_90d: 40
size_kb: 33737
archived: false
flags: ["unverified"]
risk_notes: "投稿に記載された10万超のStar、6.0時点の貢献者数・PR数・npm公開数はAnt Design本体の情報で、対象リポジトリの実績ではない。CLIのREADMEは対応言語を英語・中国語と記載しているが、日本語対応の記載は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2131385898789113867"]
fetched_at: "2026-12-27T16:43:37.895739+00:00"
---

# Ant Design CLI

## 出来ること

- 公式READMEによると、antd v3/v4/v5/v6のコンポーネント情報をローカルデータから照会できる。コマンドにはコンポーネント一覧・props・ドキュメント・デモ・Design Token・バージョン間API差分がある。プロジェクト解析、非推奨APIやアクセシビリティ等のlint、バージョン移行チェックリストとエージェント向け移行プロンプトも提供する。MCPサーバーとしてIDEエージェントに接続できる。

## 目的・背景

- READMEは、コードエージェントが適切なantd API情報を参照できるよう、コンポーネントのprops・token・demo・changelogをローカルに同梱して照会可能にする目的を説明している。README記載の機能説明であり、生成品質や解析結果の独立した実測を示すものではない。

## 依存関係

- READMEの導入例はnpm、pnpm、bunによる@ant-design/cliのグローバルインストール。MCP設定例ではnpx経由またはグローバル導入済みのantdコマンドを使う。READMEはメタデータがパッケージに同梱され、CLIの照会は完全オフラインと説明している。

## 実行条件

- READMEにはNode.jsの必要バージョンや対応OSの記載を確認できない。MCP連携にはModel Context Protocol対応のIDEが必要。READMEはClaude Code、Cursor、VS Code、Codex、Gemini CLI等を利用例として挙げている。

対応言語: READMEはCLIに含まれる各コンポーネント名・説明・ドキュメントが英語と中国語の二言語対応と説明する。READMEでは言語切替に`--lang zh`を例示。利用者の任意入力言語への対応範囲は不明。（出典: https://github.com/ant-design/ant-design-cli）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`npm install -g @ant-design/cli`で導入し、`antd info Button`でコンポーネント情報、`antd doc Button`でドキュメントを照会する。エージェントスキルは`npx skills add ant-design/ant-design-cli`で追加できる。MCPサーバーは`antd mcp`で起動する。

## 変更履歴

- 2026-12-27: 初回登録
