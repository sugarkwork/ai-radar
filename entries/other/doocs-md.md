---
name: "doocs/md（微信 Markdown 编辑器）"
genre: "other"
url: "https://github.com/doocs/md"
repo: "doocs/md"
license: "WTFPL"
stars: 13694
language: "TypeScript"
created: "2019-11-01"
updated: "2027-01-01"
forks: 2269
open_issues: 9
commits_30d: 57
commit_cadence: "daily"
commits_90d: 100
size_kb: 73186
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/leonfu2012/status/2139183175914201287"]
fetched_at: "2027-01-02T05:49:32.814160+00:00"
---

# doocs/md（微信 Markdown 编辑器）

## 出来ること

- Markdown文書を微信图文向けにレンダリング・整形する編集器。標準Markdown、KaTeX数式、Mermaid、PlantUML、GFM警告ブロック、Ruby注音拡張に対応し、コードブロックのハイライトテーマやCSSを調整できる。ローカル草稿の自動保存、ファイルのインポート・エクスポート、複数の画像アップロード先にも対応。READMEはAIモデル連携による文章作成補助やAI動画制作機能も記載している。

## 目的・背景

- READMEによると、既存のオープンソース微信Markdown編集器ではスタイルが複雑で、レイアウト調整を繰り返す必要があることを背景に、簡潔で使いやすい編集器を目指して開発された。

## 依存関係

- 開発手順ではNode.js 22以上、pnpmを使用する。npm CLIでの個別導入またはDockerイメージによる起動方法も記載されている。

## 実行条件

- オンライン編集器はChrome推奨。開発起動は `pnpm web dev`。npm CLIは `npm i -g @doocs/md-cli` の後に `md-cli` で起動し、既定ポートは8800。Dockerは `docker run -d -p 8080:80 doocs/md:latest`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発する場合はNode 22以上を用意し、README記載の手順で `pnpm i`、続けて `pnpm web dev` を実行する。利用者としてローカル起動する場合は `npm i -g @doocs/md-cli` の後に `md-cli` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
