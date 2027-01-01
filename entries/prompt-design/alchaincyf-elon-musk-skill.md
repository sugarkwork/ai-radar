---
name: "马斯克.skill（Elon Musk Perspective）"
genre: "prompt-design"
url: "https://github.com/alchaincyf/elon-musk-skill"
repo: "alchaincyf/elon-musk-skill"
license: "MIT"
stars: 616
language: "unknown"
created: "2026-04-05"
updated: "2026-12-08"
forks: 132
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 4996
archived: false
flags: ["unverified"]
risk_notes: "思考モデルの由来や実用性はREADMEの作者による説明であり、独立検証は未確認。READMEにある「50+ runtime」「55+ runtime」などの対応数は、掲載された一次資料では確認できない。MIT表記はリポジトリのライセンスであり、参照元の著作物・人物の表現を含む素材の権利条件までは示さない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138591309636284512"]
fetched_at: "2027-01-01T12:19:18.423485+00:00"
---

# 马斯克.skill（Elon Musk Perspective）

## 出来ること

- READMEでは、Elon Muskの思考モデルや意思決定ヒューリスティック、表現スタイルをまとめたAgent Skillとして説明されている。例として、第一原理思考、五段階の問題解決、理論上の最適値と現状の差の検討、反復を重視する考え方を挙げている。これらはREADMEの説明であり、効果の独立検証は未確認。

## 目的・背景

- 作者は、伝記、長時間インタビュー、工場見学、X/Twitter投稿、法廷証言、SEC資料など30以上の情報源を調査し、5つの思考モデル、8つの意思決定ヒューリスティック、表現上の特徴を抽出したと説明している。調査ファイルがリポジトリ内にあるとの記載もある。

## 依存関係

- README記載の推奨導入方法は `npx skills add alchaincyf/elon-musk-skill`。この手順ではNode.jsのnpxが必要。手動導入ではGit cloneを案内している。Agent Skills対応ランタイムでの利用を想定。

## 実行条件

- READMEはClaude Code、Codex、Cursor、OpenClaw、Hermes Agentなどのランタイムを例示している。手動導入時のskillsディレクトリと、`SKILL.md` frontmatterのnameに一致するディレクトリ名 `elon-musk-perspective` を記載。OS別の要件や各ランタイムの対応版はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `npx skills add alchaincyf/elon-musk-skill` で導入し、対応するagent runtimeで「用马斯克的视角帮我拆解这个成本结构」などと依頼する。runtimeを指定する場合はCLIに `-a codex` などを加える例がある。

## 変更履歴

- 2027-01-01: 初回登録
