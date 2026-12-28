---
name: "agent-maturity"
genre: "coding-agent"
url: "https://github.com/togishima/agent-maturity"
repo: "togishima/agent-maturity"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 7
archived: false
flags: ["unverified"]
risk_notes: "投稿の「既定で直近30日・最大10件」「2回の適格事例で反復認定」などの説明はREADMEにも記載されているが、評価の実用性や再現性は独立に確認していない。READMEは静的構造チェックと合成ケースの評価手順を案内しており、実モデルでの性能保証ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137421872212082793"]
fetched_at: "2026-12-28T15:39:21.445523+00:00"
---

# agent-maturity

## 出来ること

- ワークフローごとのAIエージェント運用を、証拠に基づいて独自の7段階モデルと6つの評価軸で点検し、手戻り・時間・品質の改善に向けた実験を1つ選ぶ。READMEの例では、独立して障害を選び、修正を計画・実装してPRを検証する作業が2回確認できれば、承認待ちでもLv6の反復実績とみなす。一方、教訓を保存しただけではLv7を確立しない。

## 目的・背景

- 運用ワークフローの成熟度を評価するための手順書。人や製品の順位付けには使わない。READMEによると既定の評価範囲は直近30日・ワークフローあたり最大10件の独立した実行記録で、反復認定には適格事例が2件必要。証拠のない項目は不明のまま扱う。

## 依存関係

- READMEの導入手順ではGitとPOSIXシェルを使用する。評価はClaude CodeまたはCodexのスキルとして利用する。

## 実行条件

- READMEにはClaude Code用として`~/.claude/skills/agent-maturity/`、Codex用として`~/.agents/skills/agent-maturity/`へ`skills/agent-maturity/SKILL.md`をコピーする手順がある。既存のコピー先ディレクトリがあると処理は停止する。実行記録を入力する前に利用許可を確認し、機微情報を除去すること。読み取り専用の指示だけでは権限境界を強制できない。

対応言語: READMEは英語版と日本語版へのリンクを掲載している。これは資料の言語であり、評価対象として処理できる自然言語の対応範囲はREADMEから確認できない。（出典: https://github.com/togishima/agent-maturity）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone --depth 1 --branch v0.1.0 https://github.com/togishima/agent-maturity.git`で取得してリポジトリへ移動し、利用するクライアントのスキル用ディレクトリを作成して`skills/agent-maturity/SKILL.md`をコピーする。新しいセッションでREADMEの架空記録例を試すと、Lv3の実行が1回として扱われ、反復実績は確認されない想定。

## 変更履歴

- 2026-12-28: 初回登録
