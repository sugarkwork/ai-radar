---
name: "improve"
genre: "coding-agent"
url: "https://github.com/danielwh2/improve"
repo: "danielwh2/improve"
license: "unknown"
stars: 151
language: "Python"
created: "2026-12-26"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 54
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できていません。READMEの改善結果・測定値は作者の記述で、独立した再現確認はありません。作者も小規模な例であり、利用者のプロジェクトでの効果は予測できないと説明しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137377002277785882"]
fetched_at: "2026-12-28T06:13:09.337411+00:00"
---

# improve

## 出来ること

- コーディングエージェントに、修正する価値のある点を一つ探させて差分を示すためのスキル。バグ、複雑さ、速度、コスト、テスト、エージェント向け指示の見直しを扱うプレイブックがある。READMEは、検証できる変更なしで終了する場合もあると説明している。

## 目的・背景

- 不具合の再現、ボトルネックの測定、テストの検証などを通じて、変更の根拠を確認しながら改善を進めることを目的としている。README掲載の結果は作者による小規模なサンプル試行であり、実際のプロジェクトで同じ改善が得られるとは限らない。

## 依存関係

- READMEに一般利用時の依存関係の一覧はありません。Python 3はサンプル評価にのみ必要と記載されています。

## 実行条件

- READMEでは、`npx skills add danielwh2/improve --skill improve -g` による導入と、Codexでの `$improve`、Claude Codeでの `/improve` の利用例を案内しています。手動導入では `skills/improve` ディレクトリ全体を `~/.agents/skills` または `~/.claude/skills` にコピーします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルを導入し、エージェントに `improve` と対象や観点を指定して依頼します。例: `improve src/export cost tests`。READMEは、観点を省略した場合は再現可能なバグ、測定されたボトルネック、安全に簡素化できるコードの順で探すと説明しています。

## 変更履歴

- 2026-12-28: 初回登録
