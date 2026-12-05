---
name: "Code2Video"
genre: "video-gen"
url: "https://github.com/showlab/Code2Video"
repo: "showlab/Code2Video"
license: "MIT"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "LLM APIが必要で、READMEはPlannerとCoderに必要と説明しています。API利用料金はREADMEの提示範囲で確認できません。"
stars: 2429
forks: 305
open_issues: 0
size_kb: 139153
created: "2025-09-29"
updated: "2026-11-17"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:28:45.187740+00:00"
---

# Code2Video

> 出典の確認日時: 2026-11-22 14:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 知識ポイントを入力として、Manimの実行可能コードを使い教育動画を生成する。Plannerがストーリーボードを展開し、Coderがコードを合成し、Criticがアンカーを使ってレイアウトを改善する構成。READMEは明瞭さ・一貫性・再現性を特徴として述べていますが、ここでは独立検証していません。

## 目的・背景

- ピクセルベースのテキスト動画生成とは異なり、実行可能なコードを動画の時間展開と空間構成の共通媒体にする教育動画生成の枠組みとして紹介されています。MMMCベンチマークは117の学習トピックを扱うとREADMEに記載されています。

## 依存関係

- READMEの手順ではsrcディレクトリでrequirements.txtからPython依存関係をインストールします。動画描画環境としてManim Community v0.19.0の公式インストールガイドを案内し、PlannerとCoderにはLLM APIが必要としています。

## 実行条件

- Python依存関係、Manim Community v0.19.0の環境設定、およびapi_config.jsonへのAPI認証情報の設定が必要です。READMEはClaude-4-Opusで最良のManimコード品質が得られると述べていますが、これは作者の説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. src/へ移動して `pip install -r requirements.txt` を実行する。2. `api_config.json` にLLM API認証情報を設定する。3. READMEのRun Agents手順に従ってエージェントを実行する。Manim Community v0.19.0の環境設定はREADMEが案内する公式インストールガイドを参照してください。

## 変更履歴

- 2026-12-05: 初回登録
