---
name: "Claude Code Skills 中文精选集"
genre: "coding-agent"
url: "https://github.com/laolaoshiren/claude-code-skills-zh"
repo: "laolaoshiren/claude-code-skills-zh"
license: "MIT"
stars: 950
language: "Python"
created: "2026-04-14"
updated: "2026-12-25"
forks: 124
open_issues: 7
commits_30d: 22
commit_cadence: "daily"
commits_90d: 59
size_kb: 2277
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はコレクションが445個以上、原创中文技能が21個とする。READMEはコレクションを487+、一括導入対象の原创中文技能を24個としており、件数が異なる。 投稿文の「445個以上」とREADMEの「487+」で件数が異なる。READMEは「24個の原创中文技能」と記載する一方、投稿文は「21個」としており、数は一致しない。個別スキルの内容や動作は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2124112847076507740"]
fetched_at: "2026-12-26T11:49:12.601196+00:00"
---

# Claude Code Skills 中文精选集

## 出来ること

- READMEは、Claude Code Skills / Agents / Pluginsを場面別にまとめた中国語向けのコレクションと説明している。README掲載の導入例では、`zh-code-reviewer`、`zh-anti-overengineering`、`zh-concise-mode`などのスキルを案内している。掲載数や各スキルの効果はREADME上の説明であり、独立検証していない。

## 目的・背景

- READMEは、数百件規模のスキルから用途に合うものを選びやすくするため、場面別に分類し、中国語説明を付けたコレクションとして紹介している。

## 依存関係

- READMEの一括導入例はClaude Code 2.1+を前提としている。個別導入例には`npx skills` CLIを使用する方法も記載されている。

## 実行条件

- READMEにはmacOS/Linux向けのシェル手順と、Windows PowerShell 5.1+向けの手順がある。Claude Codeのプラグイン市場経由で導入する手順も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code 2.1+のセッションで、README記載の次のコマンドを実行する。

```text
/plugin marketplace add laolaoshiren/claude-code-skills-zh
/plugin install zh-skills@claude-code-skills-zh
```

## 変更履歴

- 2026-12-26: 初回登録
