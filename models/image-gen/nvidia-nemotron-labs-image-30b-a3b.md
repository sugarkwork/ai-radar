---
name: "Nemotron-Labs-Image-30B-A3B"
genre: "image-gen"
url: "https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B"
model: "nvidia/Nemotron-Labs-Image-30B-A3B"
license: "other"
downloads: 5380
likes: 637
created: "2026-09-24"
updated: "2026-12-01"
flags: ["unverified"]
risk_notes: "ライセンスは非商用の研究・評価に限定される。例示環境はLinux、Python 3.12、CUDA 13.0対応NVIDIAドライバおよびH100 80GB GPU 4基を前提とする。trust_remote_code=Trueでリポジトリ内コードをロードし、生成結果には誤りや偏りがあり得るとカードに記載。モデルの実機動作は独立検証していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NVIDIAAI/status/2127086633287840172"]
fetched_at: "2026-12-15T08:19:03Z"
---

# Nemotron-Labs-Image-30B-A3B

## 出来ること

- Hugging Faceの公式モデルカードは、この配布物をテキストからラスター画像を生成する自己回帰モデルと説明し、同梱のNemotron-Labs-Image-Tokenizerで視覚トークンを画像へ復号するとしている。モデル単体の対象は画像生成。VisualCreation harnessは別コンポーネントとして案内され、WebページやPowerPoint生成のデモもharnessに属する。カードは生成が確率的で、構図・物体数・文字描画などに誤りがあり得ると注意している。

## 目的・背景

- 研究プロジェクト「Pixel as Code」のラスター画像生成コンポーネント。arXiv論文は、視覚トークンによる画像表現と、構造化成果物向けの明示的プログラムを共有の生成・描画・視覚フィードバック手順で扱う枠組みとして説明する。論文・モデルカードに掲載されたベンチマーク値は著者らの報告であり、独立実測ではない。

## 収録ファイル

- モデルカードによると、リポジトリ直下に画像生成重みのsafetensors 32 shardとモデル・tokenizerコードがあり、Nemotron-Labs-Image-Tokenizer/にL24SQ画像tokenizer/decoderを収録。

## 実行条件

- カードの推論例はLinux、Python 3.12、CUDA 13.0対応NVIDIAドライバ、NVIDIA H100 80GB GPU 4基を使用。例示依存関係はPyTorch 2.11.0、vLLM 0.21.0、Transformers 5.23.0、Pillow 12.3.0、safetensors 0.8.0、einops 0.8以上1未満、huggingface_hub 1以上3未満。カード記載の検証環境はPython 3.12.13、PyTorch 2.11.0+cu130。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例では、仮想環境を作り依存関係を導入してpip checkを実行し、hf download nvidia/Nemotron-Labs-Image-30B-A3B --local-dir ./Nemotron-Labs-Image-30B-A3B でモデル全体を取得する。続いてカード掲載のPython推論例でtokenizerのchat templateにプロンプトと画像サイズ情報を設定し、vLLMで視覚トークンを生成、同梱decoderで画像へ復号してoutput.pngに保存する。例は1024×1024、tensor parallel size 4、bfloat16を使用。幅・高さは16の倍数とし、別解像度では生成token上限とコンテキスト長に収まる必要がある。これは配布元の手順であり、ここでは実機再現していない。

## 変更履歴

- 2026-12-15: 初回登録
