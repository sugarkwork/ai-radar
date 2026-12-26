---
name: "Google Flow and Veo Prompting Skill for Consistent AI Video"
genre: "video-gen"
url: "https://github.com/agbelemi/google-flow-scripting-skill"
repo: "agbelemi/google-flow-scripting-skill"
stars: 53
forks: 11
open_issues: 5
size_kb: 210
language: "Python"
created: "2026-07-23"
updated: "2026-07-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/JamesDa55049936/status/2136477083102826521"]
fetched_at: "2026-12-26T12:01:28.530630+00:00"
---

# Google Flow and Veo Prompting Skill for Consistent AI Video

## 出来ること

- Google Flow、Veo、Gemini Omni Flashを使う動画制作向けに、キャラクターや場所の参照管理、複数シーンの連続性設計、絵コンテ用プロンプト生成、動画プロンプトの検証を行うSkillを提供する。READMEでは、検証ツールがモデルや生成結果そのものの視覚確認・連続性判断を代替しないとしている。

## 目的・背景

- READMEによると、独立したAI動画生成では顔、服装、セット、道具などの一貫性やクリップの接続が保証されないため、参照名、キャスト・環境・道具・状態の一覧、絵コンテ、自己完結したセグメントプロンプト、機械的な検証、人による監査を制作フローに組み込む。Googleとは提携していない非公式ワークフローと説明されている。

## 依存関係

- READMEに依存パッケージの一覧や必須バージョンの明記はない。

## 実行条件

- README記載の導入対象は claude-code、cursor、windsurf、generic。PythonインストーラーとBash・PowerShellランチャーが案内されている。FlowやGemini APIのモデル・モード・尺の例は現行機能に依存するとREADMEが説明しており、実際の利用時は対象インターフェースの対応状況を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneして `python scripts/verify_package.py .` を実行し、続けて `python scripts/install.py --tool cursor` で導入する。導入せずに使う場合は `SKILL.md` をAIコーディングアシスタントで開くか、`reference/PLAYBOOK.md` と必要な専門ファイルを会話に貼り付ける。動画スクリプト検証例は `python scripts/validate.py video-script.md --segment-length 8 --surface flow --model veo-3.1-fast --mode text-to-video --beat-mode exact`。

## 変更履歴

- 2026-12-26: 初回登録
