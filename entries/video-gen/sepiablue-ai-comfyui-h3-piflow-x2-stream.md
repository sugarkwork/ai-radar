---
name: "ComfyUI H3 piFlow X2 Stream"
genre: "video-gen"
url: "https://github.com/sepiablue-ai/ComfyUI-H3-piFlow-X2-Stream"
repo: "sepiablue-ai/ComfyUI-H3-piFlow-X2-Stream"
license: "GPL-3.0"
stars: 10
language: "Python"
created: "2026-11-23"
updated: "2026-11-23"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 1626
archived: false
flags: ["unverified"]
risk_notes: "速度・画質・音声の結果はREADME記載の作者による測定・評価。RTX 50シリーズでは未実機テストで、動作保証なし。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sep_is_heim/status/2124816029037760771"]
fetched_at: "2026-12-27T11:24:14.166025+00:00"
---

# ComfyUI H3 piFlow X2 Stream

## 出来ること

- ComfyUIでpi-H3とSpark-H3のsparse attention、X2 VAEを組み合わせ、音声付き動画を生成するワークフローを提供する。READMEでは5秒・1088×1920の生成例と、RTX 4070 12GBでの作者測定値を掲載。ワークフローはGPU世代別に用意されている。

## 目的・背景

- READMEでは、公式pi-H3 DWDと比較する2ステップの動的LoRA経路およびfused経路を説明している。fused経路は事前にモデル変換が必要で、変換に約2.5分とBF16モデルのダウンロードが必要。

## 依存関係

- ComfyUI native nodesのほか、ComfyUI-piFlow、Spark-H3、ComfyUI-H3-X2-Streamを使用する。WindowsではPyTorchに合ったTritonビルドが必要とREADMEに記載。リポジトリ自身はカスタムノードを含まず、ワークフロー、変換ツール、セットアップ用バッチファイルを含む。

## 実行条件

- README記載の対象環境はWindowsとNVIDIA RTX 30・40・50シリーズ。RTX 50シリーズ向けは未実機テストで動作未保証。作者の開発・測定環境はRTX 4070 12GB、ComfyUI 0.45.0、Python 3.13.13、PyTorch 2.14.0+cu130。別環境では速度や品質が異なる可能性があると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIを停止し、このリポジトリを任意のフォルダに置いて、README記載の形式で `setup.bat "C:\ComfyUI\ComfyUI" "C:\ComfyUI\.venv\Scripts\python.exe" --install-dependencies` を実行する。Python引数を省く場合は対象ComfyUIのPortable Python、`.venv`、`venv`から候補を検出し、候補が1つの場合に限り使用する。最初はモデル変換不要のdynamic LoRA経路から試す手順が案内されている。

## 変更履歴

- 2026-12-27: 初回登録
