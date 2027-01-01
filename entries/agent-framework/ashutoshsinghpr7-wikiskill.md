---
name: "WikiSkill"
genre: "agent-framework"
url: "https://github.com/ashutoshsinghpr7/wikiskill"
repo: "ashutoshsinghpr7/wikiskill"
license: "MIT"
stars: 298
language: "Python"
created: "2026-08-29"
updated: "2026-09-15"
forks: 28
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 424
archived: false
flags: ["unverified"]
risk_notes: "未確認: READMEに掲載された実行結果の独立再現性。README記載の結果は作者側の報告であり、独立実測として扱わない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137760617335328936"]
fetched_at: "2027-01-01T09:28:17.337359+00:00"
---

# WikiSkill

## 出来ること

- READMEによると、WikiSkillはエージェントの実行トレースをパターン知識として永続Wikiへまとめ、スキルの作成・修正案を提案する進化ループを実装する。提案されたスキル変更は検証タスクで評価し、最高スコアを厳密に上回る場合に保持し、それ以外はスキルをロールバックする。Wikiはロールバックしない。READMEはHermes Agentを参照バックエンドとし、Claude Code、Codex、GitHub Copilot CLIも同梱対応と記載している。

## 目的・背景

- READMEは、通常のエージェントセッションで得た教訓がセッション終了後に失われる課題に対し、実行トレースから再利用可能なパターンをWikiへ蓄積し、検証を通ったスキル変更だけを残す仕組みとして説明している。

## 依存関係

- READMEのQuickstartはPython 3.10以上と`pip install wikiskill`を記載。進化ループは選択したエージェントバックエンドとモデルを利用する。モデルプロバイダーや認証の具体的条件は、提示されたREADME範囲からは確認できない。

## 実行条件

- README記載の最短例は`wikiskill init demo`、`wikiskill status`、`wikiskill evolve --iters 3`。ワークスペースは現在の作業ディレクトリ配下の`./workspaces/<domain>/`に作成される。READMEにはPython 3.10以上と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart: `pip install wikiskill`で導入し、`wikiskill init demo`でワークスペースとデモベンチを作成、`wikiskill status`で状態を確認し、`wikiskill evolve --iters 3`で進化ループを実行する。

## 変更履歴

- 2027-01-01: 初回登録
