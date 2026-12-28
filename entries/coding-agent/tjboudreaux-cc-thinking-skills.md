---
name: "Claude Code Thinking Skills"
genre: "coding-agent"
url: "https://github.com/tjboudreaux/cc-thinking-skills"
repo: "tjboudreaux/cc-thinking-skills"
license: "MIT"
stars: 1841
language: "JavaScript"
created: "2026-01-28"
updated: "2026-08-07"
forks: 202
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3724
archived: false
flags: ["unverified"]
risk_notes: "READMEの監査説明では、全28 Skillが手動起動のみで、自動保持判定はなく、科学的方法Skillの暫定結果は+4.0ポイント（有用性の基準+5ポイント未満）かつ証拠に不足がある。効果は未確認で、精度向上の保証はない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130846461432930631"]
fetched_at: "2026-12-28T06:32:57.118356+00:00"
---

# Claude Code Thinking Skills

## 出来ること

- 診断・意思決定・創造・リスク・実行・製品・戦略に関する28個のAgent Skillsを収録。各Skillは明確な手順を持つ。問題に合う枠組みが不明な場合はthinking-model-routerを使い、NONE、1つ、または補完的な最大3つのSkillを選べる。

## 目的・背景

- 複雑な問題に構造化された推論の枠組みを与える公開カタログ。READMEは精度向上を保証せず、評価結果は限定的な証拠として扱うよう説明している。

## 依存関係

- Agent Skillsに対応するツールで利用する。Skill CLIのインストール例は`npx skills add tjboudreaux/cc-thinking-skills`。READMEにはNode.jsの検証スクリプトとローカル評価コマンドも記載されている。

## 実行条件

- Claude Code、GitHub Copilot、Codex、Cursorなどの互換ツールを対象としてREADMEに記載。Claude Codeではプラグイン経由または`~/.claude/skills/`、`.claude/skills/`から読み込める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skill CLIで`npx skills add tjboudreaux/cc-thinking-skills`を実行して導入する。枠組みを選びたい場合は`Use thinking-model-router to choose the right framework for this problem.`と指示し、対象が明確なら個別Skillを直接指定する。

## 変更履歴

- 2026-12-28: 初回登録
