---
name: "赛博算命 Skill"
genre: "coding-agent"
url: "https://github.com/jinchenma94/bazi-skill"
repo: "jinchenma94/bazi-skill"
license: "MIT"
stars: 4469
language: "Python"
created: "2026-04-04"
updated: "2026-12-11"
forks: 668
open_issues: 14
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 35
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はClaude Code / Codexでの利用を述べていますが、対象リポジトリのREADMEが説明するのはClaude Code用Skillで、Codex対応は記載されていません。 投稿はClaude Code / Codexで使えると述べていますが、READMEが説明するのはClaude Code用Skillです。Codex対応は確認できません。命理分析の正確性や実用性は独立検証されていません。READMEは伝統文化学習・娯楽向けとし、分析結果を意思決定の根拠にしないよう記載しています。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/ruyi3699/status/2122033641224093835"]
fetched_at: "2026-12-19T17:13:18.515298+00:00"
---

# 赛博算命 Skill

## 出来ること

- READMEによると、対話形式で氏名・生年月日・出生時刻・性別・出生地などを収集し、四柱八字を排盤して、大運・流年を計算します。日主の強弱、十神、五行、格局、大運・流年を分析し、仕事・感情・健康などについて提案すると説明されています。九冊の古典命理書を参照すると記載されています。

## 目的・背景

- Claude Code向けの八字排盤・命理分析Skillです。READMEは伝統文化の学習と娯楽を用途として挙げ、結果を意思決定の根拠にしないよう注意しています。

## 依存関係

- READMEによると、排盤スクリプトはPython 3.6以降と標準ライブラリを使用し、pipによる追加パッケージは不要です。

## 実行条件

- READMEはClaude Code用Skillとして説明しています。Claude CodeはGitリポジトリのルートにある `.claude/skills/` からSkillを検索すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitリポジトリのルートで `mkdir -p .claude/skills` と `git clone https://github.com/jinchenma94/bazi-skill .claude/skills/bazi` を実行してプロジェクトに導入します。全プロジェクトで使う場合は `~/.claude/skills/bazi` にクローンします。Claude Codeで「算八字」「看八字」「bazi」などを入力すると出生情報の入力に進み、確認後、READMEの例では `python3 scripts/pai_pan.py --solar 1990-05-15 --shichen 午 --sex 男` を実行します。

## 変更履歴

- 2026-12-19: 初回登録
