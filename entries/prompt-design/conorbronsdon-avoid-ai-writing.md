---
name: "avoid-ai-writing"
genre: "prompt-design"
url: "https://github.com/conorbronsdon/avoid-ai-writing"
repo: "conorbronsdon/avoid-ai-writing"
license: "MIT"
stars: 7073
language: "JavaScript"
created: "2026-03-06"
updated: "2026-12-25"
forks: 607
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7296
archived: false
flags: ["unverified"]
risk_notes: "READMEはルールと同梱検出器が英語向けと説明している。他言語版は独立して保守されるコミュニティ版として案内されており、このリポジトリ自体の日本語対応は確認できない。検出結果は証明ではなくシグナルであり、READMEは人物に関する判断の唯一の根拠にしないよう注意している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131713262043435097"]
fetched_at: "2026-12-27T11:10:34.443562+00:00"
---

# avoid-ai-writing

## 出来ること

- READMEによると、AIらしい文章パターンの監査と書き換えを行うAgent Skills。Rewrite（既定）、Detect、Edit、Structureの4モードを説明している。検出器は英語向けに調整されている。

## 目的・背景

- READMEは検出結果を著者判定の証明ではなくシグナルと位置づけ、採点・学術的誠実性・採用・出版・帰属の判断で単独の根拠にしないよう案内している。

## 依存関係

- README抜粋から依存関係の詳細は確認できない。

## 実行条件

- READMEではClaude Code、Codex、OpenClaw、Hermesなどagentskills.io互換エージェントで利用できると説明。OSや実行環境の詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例ではエージェントのスキルとして`/avoid-ai-writing --mode rewrite --voice-profile voice.newsletter.md --file draft.md`または`/avoid-ai-writing --mode edit --sample previous-post.md --file draft.md`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
