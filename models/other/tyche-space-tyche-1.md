---
name: "Tyche-1"
genre: "other"
url: "https://huggingface.co/tyche-space/tyche-1"
model: "tyche-space/tyche-1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能・速度は配布者の報告。生成コードの実行には外部実行環境が必要。必要メモリはコンテキスト長や推論環境に依存する。"
downloads: 184
likes: 2
created: "2026-12-16"
updated: "2026-12-18"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133545496102989878"]
fetched_at: "2026-12-25T03:57:58Z"
---

# Tyche-1

## 出来ること

- 観測データ解析用のPythonコードを生成する天文学特化モデル。配布者は外部実行環境と組み合わせたコード実行・修正を説明している。Astro2Method-50では43/50、86.0%、36.7秒と報告。Sentinel-2 EO OSCDでは基盤モデル94.4%に対し37.5%と報告され、他分野への適用には注意が必要。

## 目的・背景

- Inkling-2-Miniを観測天文学向けに追加学習した26Bモデル。NVFP4+BF16、約19GB、1Mトークンのコンテキストを公称する。光学、赤外、電波、X線などの観測アーカイブ解析を想定。

## 収録ファイル

- Hugging Faceでモデル重みを配布。モデルカードにはLICENSE、NOTICE、PROMPTING_GUIDE.md、CITATION.cffへの案内がある。

## 実行条件

- 公式カードはSGLangでのNVFP4ローカル配信を案内。科学計算にはAstropy、SciPy、NumPyなどを使用。候補天体の報告前には人間による確認とアーカイブ照合を求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では `python -m sglang.launch_server --model-path tyche-space/tyche-1 --context-length 1050000 --port 8888 --quantization nvfp4` で起動する。推奨設定はtemperature=0、max_tokens=8192、reasoning_effortはlowまたはmedium。生成コードは隔離環境で確認してから実行する。

## 変更履歴

- 2026-12-25: 初回登録
