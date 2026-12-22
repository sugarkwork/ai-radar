---
name: "docu.md skills（documd-visuals）"
genre: "coding-agent"
url: "https://github.com/markdown-viewer/skills"
repo: "markdown-viewer/skills"
license: "CC-BY-4.0"
stars: 3441
language: "JavaScript"
created: "2026-01-31"
updated: "2026-10-05"
forks: 194
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1536
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2122343307934130522"]
fetched_at: "2026-12-22T02:55:43.776476+00:00"
---

# docu.md skills（documd-visuals）

## 出来ること

- READMEによると、documd-visualsは31の目的領域、183のシナリオ、242の図表例を案内するAgent Skills形式のパッケージです。PlantUML、Vega/Vega-Lite、ECharts、Infographic、HTMLを使う作図例を示し、Markdown内の図表ソースを編集できる形で記述します。READMEは例を「verified」と表現していますが、これはリポジトリ作者の説明です。

## 目的・背景

- 利用者の目的に応じて作図例とエンジンを選ぶためのスキルとして構成されています。READMEでは、図表をMarkdown内のテキストとして作成し、docu.md viewerで表示する流れを説明しています。

## 依存関係

- スキルパッケージの導入と、任意の書き出しCLI `@markdown-viewer/documd` は別です。READMEは、スキル導入時にCLIはインストールされないと説明しています。

## 実行条件

- README記載の推奨導入方法は `npx skills add markdown-viewer/skills` です。Claude Codeへの手動配置、claude.aiのプロジェクト知識への追加、GitHub Copilot / VS Codeの `.github/skills/` 配置も案内されています。CLIで書き出す場合は `npx @markdown-viewer/documd report.md report.docx`、図表ソースから画像へ書き出す場合は `npx @markdown-viewer/documd architecture.puml architecture.svg` の例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add markdown-viewer/skills` でスキルを導入します。READMEによると、複数のAIコーディングエージェントで利用できます。2. エージェントに作成したい図表を依頼し、目的に合った例やエンジンを選ばせます。3. 文書や図表をファイルに書き出す場合は、別途 `npx @markdown-viewer/documd report.md report.pdf` などのCLIコマンドを使います。CLIのインストールや実行条件は利用環境に応じて確認してください。

## 変更履歴

- 2026-12-22: 初回登録
