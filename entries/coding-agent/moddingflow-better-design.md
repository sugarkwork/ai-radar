---
name: "Better Design"
genre: "coding-agent"
url: "https://github.com/Moddingflow/better-design"
repo: "Moddingflow/better-design"
stars: 137
forks: 6
open_issues: 1
size_kb: 2134
language: "JavaScript"
created: "2026-09-26"
updated: "2026-10-27"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2125767746881486920"]
fetched_at: "2026-12-30T01:32:02.548087+00:00"
---

# Better Design

## 出来ること

- AIコーディングエージェントに、プロダクトに合わせたビジュアル方針の検討、既存のDESIGN.mdやデザイントークンの利用、レイアウト・操作・アクセシビリティの確認を促す。READMEは新規作成、改善、監査、計画の利用例を挙げている。

## 目的・背景

- ウェブサイトやアプリなどのUI設計について、既存の技術構成やデザインシステムを踏まえた再利用可能な作業手順をエージェントに与えることを目的とする。

## 依存関係

- スキル自体にAPIキー、MCPサーバー、ランタイムパッケージは不要とREADMEに記載されている。インストーラーにはNode.jsとGitが必要。任意の検査には種類に応じてPythonまたはNode.jsとブラウザーが必要。

## 実行条件

- Codex、Claude Code、CursorなどAgent Skillsに対応するエージェント向け。任意の検査ではPython 3.10以上、またはNode.js 22以上とChrome、Chromium、Edgeを使用する。エージェント自体の利用条件は別途必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトのルートで `npx skills add Moddingflow/better-design --skill better-design` を実行し、インストーラーでエージェントを選ぶ。その後、エージェントにbetter-designを使うよう指定し、対象画面や維持すべきブランド、確認したい操作や画面サイズを伝える。

## 変更履歴

- 2026-12-30: 初回登録
