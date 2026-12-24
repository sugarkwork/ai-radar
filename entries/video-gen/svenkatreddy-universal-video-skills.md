---
name: "Universal Video Skills"
genre: "video-gen"
url: "https://github.com/svenkatreddy/universal-video-skills"
repo: "svenkatreddy/universal-video-skills"
license: "MIT"
stars: 34
language: "Python"
created: "2026-10-09"
updated: "2026-12-24"
forks: 5
open_issues: 2
commits_30d: 21
commit_cadence: "daily"
commits_90d: 42
size_kb: 2676
archived: false
flags: ["unverified"]
risk_notes: "モデル別仕様は古くなる可能性があるとREADMEに記載。計画に数値やモデル仕様を使う前に確認が必要。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/joganicpe/status/2135874203006230860"]
fetched_at: "2026-12-24T12:24:53.222059+00:00"
---

# Universal Video Skills

## 出来ること

- READMEによると、動画制作向けの12スキルを収録。企画の振り分け、ショット設計、カメラ・照明の指示、キャラクター一貫性、音声・字幕、既存映像の編集、動画の結合と納品、ショット単位のQA、VeoのWebワークフロー、Muse Video 2のワークフローを扱う。モデル別アダプターでMuse、Veo、Sora、Kling、Runwayなど向けにプロンプトを変換する。動画そのものは生成せず、エージェントに制作手順を教えるパックと説明されている。

## 目的・背景

- READMEは、特定の生成ツールに固定されずに使える制作手順と継続性管理、レビュー工程を提供する目的を説明している。各技能はSKILL.mdから詳細な参照資料へ案内する構成で、全技能または必要な技能だけを導入できる。

## 依存関係

- READMEでは、Agent Skills形式を読み込めるエージェントで動作すると説明し、Claude Code、Muse、Gemini CLI、Grok、Cursor、Codexなどを例示している。個別モデルの利用条件や外部サービスの依存関係は、添付READMEだけでは確認できない。

## 実行条件

- READMEに記載された導入例は `npx skills add svenkatreddy/universal-video-skills` と `npm install universal-video-skills`。エージェント別の導入先は `docs/install.md` にあると案内されている。READMEだけではOSや各エージェントの詳細な実行要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例: `npx skills add svenkatreddy/universal-video-skills`。利用開始時は `video-production` から制作工程を振り分ける。既存映像を編集する場合は、タイムスタンプ付きトランスクリプトから編集計画を作り、ローカルでレンダリングして生成物を確認する流れが説明されている。

## 変更履歴

- 2026-12-24: 初回登録
