---
name: "Claude Live Status"
genre: "coding-agent"
url: "https://github.com/kromminga15-prog/Claude-Live-Status"
repo: "kromminga15-prog/Claude-Live-Status"
stars: 101
forks: 10
open_issues: 2
size_kb: 3367
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2137841055001358732"]
fetched_at: "2026-12-29T18:09:05.348163+00:00"
---

# Claude Live Status

## 出来ること

- 作者によると、Claude Codeの利用上限、エージェントの作業状況と残り時間の見積もり、タスクの手順、提案、プロジェクト画像、ロードマップをパネルに表示できる。提案は利用者が選んでプロンプト欄に入れ、自分で送信する。残り時間は推定値。

## 目的・背景

- Claude Codeで誰が何を作業しているかを把握するためのコミュニティ製プラグイン。Anthropic製ではない。進捗の割合は各サブエージェントに報告を求めて得るため、エージェントごとに追加のトークンを消費する。

## 依存関係

- Claude Codeのプラグインとして導入する。プロジェクト画像の検索にはWindowsではPowerShell、Macではzshのスクリプトを使用する。

## 実行条件

- READMEはWindowsとMacのデスクトップアプリでの完全対応を説明している。ターミナルなど他の環境では同じ内容をテキストで表示し、カードの並べ替え矢印は表示しない。ロードマップ表示にはプロジェクト内のdocs/roadmap.jsonが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code内で `/plugin install live-status --marketplace kromminga15-prog/Claude-Live-Status` を実行する。`/live-status` でパネルの表示・非表示を切り替えられる。

## 変更履歴

- 2026-12-29: 初回登録
