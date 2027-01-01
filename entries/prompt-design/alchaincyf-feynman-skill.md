---
name: "费曼.skill（Feynman Skill）"
genre: "prompt-design"
url: "https://github.com/alchaincyf/feynman-skill"
flags: ["unverified"]
risk_notes: "「50+ runtime」対応や、提示された思考枠組みの効果はREADMEの作者による説明であり、独立した互換性確認・効果測定は未確認。"
repo: "alchaincyf/feynman-skill"
stars: 343
forks: 83
open_issues: 0
size_kb: 175
language: "unknown"
created: "2026-04-05"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138591309636284512"]
fetched_at: "2027-01-01T12:21:18.223074+00:00"
---

# 费曼.skill（Feynman Skill）

## 出来ること

- READMEによると、フェインマンに着想を得た5つの心智モデル、8つの意思決定ヒューリスティック、表現スタイルをまとめたAgent Skill。例として「命名≠理解」「反自欺原則」「貨物崇拜検出」「具体から一般へ」などを挙げ、質問への応答でこれらの枠組みを使う構成を説明している。

## 目的・背景

- 作者は、語録集ではなく、フェインマンの思考法を再利用できる認知フレームワークとしてまとめたものと説明している。READMEには、著作、講演、インタビュー、チャレンジャー号調査報告書など40以上の資料を調査したとの記載がある。

## 依存関係

- README記載の推奨導入方法は `npx skills add alchaincyf/feynman-skill`。これはvercel-labs/skillsのCLIを使う方法として説明されている。手動導入ではリポジトリをruntimeのskillsディレクトリへcloneする方法も掲載。依存パッケージや各runtimeごとの追加要件は、提示されたREADME本文では特定できない。

## 実行条件

- READMEはAgent Skillsプロトコルを基礎とし、Claude Code、Codex、Cursor、OpenClaw、Hermes Agentなどのskills-compatible runtimeで利用できると説明している。また、非対応runtimeでは `SKILL.md` を対話へ貼り付けて参考資料として使う方法を記載。個別runtimeのバージョン条件や互換性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド `npx skills add alchaincyf/feynman-skill` で導入する。runtimeを指定する場合は `-a codex` などを追加する。手動導入時はディレクトリ名を `feynman-perspective` にするようREADMEに記載されている。

## 変更履歴

- 2027-01-01: 初回登録
