---
name: "张一鸣.skill"
genre: "prompt-design"
url: "https://github.com/alchaincyf/zhang-yiming-skill"
repo: "alchaincyf/zhang-yiming-skill"
license: "MIT"
stars: 193
language: "unknown"
created: "2026-04-06"
updated: "2026-10-13"
forks: 51
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 152
archived: false
flags: ["unverified"]
risk_notes: "The README's claims about research depth, runtime compatibility, and the behavior or quality of generated responses are not independently verified. The supplied README does not establish the skill's actual dependencies or runtime requirements beyond listing installation methods and runtimes."
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138591309636284512"]
fetched_at: "2027-01-01T12:20:31.722345+00:00"
---

# 张一鸣.skill

## 出来ること

- Zhang Yimingを題材にしたAgent Skill。READMEでは、5つの心的モデルと7つの意思決定ヒューリスティックを使い、組織課題やAI戦略などの相談に応答する構成と説明されている。例として、小規模な検証から始める考え方や、表面的な問題を分解する回答を掲載。応答の本人らしさや分析効果は作者による説明・作例で、独立検証されていない。

## 目的・背景

- READMEは、語録集ではなく思考枠組みを実行するSkillとして紹介している。作者は、演説・インタビュー等を調査して心的モデル、意思決定のヒューリスティック、表現上の特徴をまとめたとしている。調査の網羅性や各内容の正確性は独立に確認されていない。

## 依存関係

- READMEに明示されたインストール経路は `npx skills add alchaincyf/zhang-yiming-skill`、またはリポジトリを各ランタイムのskillsディレクトリへcloneする方法。npm/Node.jsのバージョンや追加依存パッケージは記載されていない。

## 実行条件

- READMEはAgent Skills互換ランタイムでの利用を案内し、Claude Code、Codex、Cursor、OpenClaw、Hermes Agentなどを例示している。手動利用では `SKILL.md` を対話へ貼り付ける方法も記載。対応ランタイムの網羅性、各OS条件、実際の動作はREADMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Agent Skills対応環境で `npx skills add alchaincyf/zhang-yiming-skill` を実行する。2. エージェントに「組織の問題を張一鸣の視点で分析して」などと依頼する。READMEには、ランタイムを指定する場合の `-a` オプションと、手動cloneの方法も記載されている。

## 変更履歴

- 2027-01-01: 初回登録
