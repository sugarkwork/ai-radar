---
name: "affectUI"
genre: "agent-framework"
url: "https://github.com/flohoeller/affectui"
repo: "flohoeller/affectui"
stars: 2006
forks: 132
open_issues: 1
size_kb: 20462
language: "TypeScript"
created: "2026-10-03"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 92
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ame18036394/status/2134519850924159301"]
fetched_at: "2026-12-21T10:31:32.716663+00:00"
---

# affectUI

## 出来ること

- READMEによると、ツール呼び出し、実行トレース、承認、コンテキストなどを表示するReact UIを提供する。Agent TreeやTrace Waterfallなど一部の展示項目は有料のPro版で、リポジトリには含まれない。

## 目的・背景

- AIエージェントの動作をアプリ内で可視化するためのUI部品集。エージェント向けの表示に加え、入力、メニュー、チャートなどの一般的なUIも対象とする。

## 依存関係

- READMEではReact 19を掲示。各コンポーネントはスタイルを内包する単一のTSXファイルで、Tailwindやアニメーションライブラリは不要と説明されている。

## 実行条件

- Reactアプリへの組み込みを想定。ダークモードは祖先要素の `dark` クラスまたは `data-theme="dark"` で切り替える。OSやNode.jsの最低バージョンは取得済みREADME範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内するshadcn CLIで必要なコンポーネントを追加する。Claude Code、Cursor、CodexからMCPサーバー経由で追加する方法も案内されている。設定詳細は https://www.affectui.com/docs を参照。

## 変更履歴

- 2026-12-22: 初回登録
