---
name: "Motion Starter Kit"
genre: "video-gen"
url: "https://github.com/motalim-ai/motion-starter-kit"
repo: "motalim-ai/motion-starter-kit"
license: "MIT"
stars: 80
language: "TypeScript"
created: "2026-10-11"
updated: "2026-10-17"
forks: 32
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 91743
archived: false
flags: ["prompt-injection", "unverified"]
risk_notes: "READMEにAIエージェントへcloneや追加指示の実行を促す記述がある。候補の評価根拠としては扱わず、添付README内の機能・手順の記述のみ確認した。 スタイル分析や動画生成の効果はREADMEの説明に基づく。独立した動作確認は未実施。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Yarad_ai/status/2125649597653537230"]
fetched_at: "2026-12-29T02:50:24.141764+00:00"
---

# Motion Starter Kit

## 出来ること

- Remotionを使ったモーショングラフィックス動画制作のためのリポジトリ。READMEにはplotter、doodle、whiteboard、chalkboard、stickman、isometric、fake3d、infographic、map-journey、productの10スタイルが記載されている。参照動画を使う場合は、スタイルを分析してSTYLE.mdにまとめ、Remotionでシーンを作り、Studioで確認してから承認後にレンダーする手順が示されている。ロゴアニメーション用の別プロジェクトも含む。これらの機能説明はREADMEに基づき、独立した動作確認はしていない。

## 目的・背景

- Remotionとコーディングエージェントを使い、既存のスタイル例または利用者が用意した参照動画をもとに動画を制作するためのテンプレートと手順を提供する。

## 依存関係

- README記載の要件はNode.js 18以上、ffmpeg、uv。音声の単語タイミング抽出を初めて行う場合はPyTorchとアラインメントモデルをダウンロードし、合計約2GBと説明されている。Remotionの初回画像・プレビュー生成では約90MBのブラウザーをダウンロードすると記載。

## 実行条件

- READMEはClaude Code、Codex、Antigravityでの利用手順を案内している。動画プロジェクトはvideo/、ロゴアニメーションはlogo/にあり、video/ではnpm run studioでプレビュー、承認後にnpm run render -- --approvedでレンダーする手順。必要な環境や手順の実動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、空のフォルダーで対応するコーディングエージェントを開き、リポジトリURLと作りたい動画の内容・スタイルを伝える。参照動画を使う場合はreference/に置く。エージェントが準備、スタイル分析、台本とシーン計画、Remotionでの制作を進め、Remotion Studioで確認する。レンダーは利用者が承認してから行う。

## 変更履歴

- 2026-12-29: 初回登録
