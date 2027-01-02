---
name: "DreamLite2 MLX"
genre: "image-gen"
url: "https://huggingface.co/VisualInference/DreamLite2-MLX"
model: "VisualInference/DreamLite2-MLX"
license: "cc-by-nc-4.0"
downloads: 0
likes: 1
created: "2026-12-31"
updated: "2026-12-31"
flags: []
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2138895345417322712"]
fetched_at: "2027-01-02T01:47:14.104536+00:00"
---

# DreamLite2 MLX

## 出来ること

- Apple silicon Mac上でDreamLite2のMobileまたはBaseを使い、テキストから画像を生成する。Mobileは4ステップ、Baseは既定20ステップで、CLIとPython APIが用意されている。モデルカードではMobileとBaseの生成例、解像度、実行時間を掲載している。標準ComfyUI checkpoint loaderでは直接読み込めない。

## 目的・背景

- ByteDanceのDreamLite2をMLX向けに変換し、Apple siliconでローカル推論するための配布。配布者の説明では、Baseの重みはFP32からBF16に変換し、MobileのBF16 transformerを保持している。

## 収録ファイル

- Base/Mobileのモデル重み、MLX推論スクリプト、依存関係ファイル、検証スクリプト、ベンチマーク・例示用ファイルが配布ページに案内されている。両variantのダウンロード容量は例示ファイルを除き約3.07 GB、片方のみは約2.30 GBと記載。

## 実行条件

- Apple silicon Mac、Python 3.12、Hugging Face CLIが必要。配布者はPyTorchやDiffusersを使わずローカル推論できると説明している。重みは非商用ライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページから `hf download VisualInference/DreamLite2-MLX --exclude 'examples/*' --local-dir DreamLite2-MLX` で取得し、ディレクトリ内でPython 3.12の仮想環境を作成、`python -m pip install -r requirements.txt`、`python verify.py` の順に実行する手順が掲載されている。CLI例は `python dreamlite_mlx.py "プロンプト" --variant mobile --seed 7 --output mobile.png`。詳細なvariant別取得・検証、Python API、解像度制約はモデルカードを参照。

## 変更履歴

- 2027-01-02: 初回登録
