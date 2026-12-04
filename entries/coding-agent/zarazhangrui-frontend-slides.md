---
name: "Frontend Slides"
genre: "coding-agent"
url: "https://github.com/zarazhangrui/frontend-slides"
repo: "zarazhangrui/frontend-slides"
license: "MIT"
stars: 33563
language: "JavaScript"
created: "2026-01-28"
updated: "2026-06-23"
forks: 2552
open_issues: 72
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 582
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/GaoShanZkk/status/2128040860269076676"]
fetched_at: "2026-12-03T03:41:51.517545+00:00"
---

# Frontend Slides

## 出来ること

- コーディングエージェントを使ってHTMLプレゼンテーションを一から作成したり、PowerPointをWebスライドに変換したりするためのスキル。スタイルのプレビューを比較して選び、選択したデザインでプレゼンテーションを作る手順が示されている。PowerPoint変換では、テキスト・画像・ノートを抽出して内容を確認してからHTMLを生成する手順が記載されている。

## 目的・背景

- CSSやJavaScriptの知識がない利用者でもWebプレゼンテーションを作れるようにすることを目的としている。言葉でデザインを指定する代わりに、生成されたプレビューからスタイルを選ぶ方式を説明している。これらはREADMEに記載された作者側の説明であり、独立した効果検証ではない。

## 依存関係

- READMEは、生成されるプレゼンテーションをインラインCSS・JavaScriptを含む単一HTMLファイルと説明し、npm、ビルドツール、フレームワークは不要としている。PowerPoint変換を含む各機能の追加条件はREADMEの記載範囲では特定できない。

## 実行条件

- Claude Codeではマーケットプレイス経由または手動でインストールし、プラグインの場合は`/frontend-slides:frontend-slides`、手動インストールの場合は`/frontend-slides`を使う。READMEはCodex、Kimi Code、OpenCode、Gemini CLIなど、リポジトリを読める他のローカルコーディングエージェントでも利用可能としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは、まず`/plugin marketplace add https://github.com/zarazhangrui/frontend-slides`を実行し、完了後に別のメッセージで`/plugin install frontend-slides@frontend-slides`を実行する。その後`/frontend-slides:frontend-slides`を使う。他のエージェントではリポジトリURLを渡して`SKILL.md`から参照するようREADMEが案内している。

## 変更履歴

- 2026-12-04: 初回登録
