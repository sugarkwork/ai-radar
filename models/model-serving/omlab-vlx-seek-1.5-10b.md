---
name: "VLX-Seek-1.5-10B"
genre: "model-serving"
url: "https://huggingface.co/omlab/VLX-Seek-1.5-10B"
model: "omlab/VLX-Seek-1.5-10B"
license: "other"
flags: ["unverified"]
risk_notes: "投稿者はNVIDIAで約24GB VRAM、Macで36GB以上の統一メモリを目安としているが、公式READMEでこの値を確認できず、必要量は不明。実用時の再現性・動作は未確認。公式README記載のOSはLinux（CUDA/NPU）とApple Silicon macOS（MPS）。Hugging Faceのモデルカードではライセンス表記がomai-1.0、入力の計測値はotherとなっており、公式リポジトリのLICENSEはOmAI Model License v1.0。モデルの商用利用条件を確認すること。"
downloads: 112040
likes: 51
created: "2026-07-22"
updated: "2026-12-01"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2122498200305344965"]
fetched_at: "2026-12-22T12:20:23.379401+00:00"
---

# VLX-Seek-1.5-10B

## 出来ること

- 公式モデルカードとREADMEでは、画像内の対象検出・位置特定、表現に合う物体インスタンスの識別、領域単位のOCR・説明・質問応答、物体数カウント、一般的な画像質問応答を用途として説明。候補領域を作り、モデルが領域参照を出力する仕組み。提案領域の取りこぼしや、遮蔽・ぼけ・低解像度・曖昧な指示などで誤る可能性があり、誤検出を完全にはなくさないと公式資料に記載。

## 目的・背景

- 10Bパラメータの視覚言語モデル。公式説明では、座標値を直接生成する方式に代えて、候補領域を参照可能なトークンとして扱い、画像とテキストの指示に対応する領域を選ぶ設計。公式資料が述べる方式と効果の説明であり、独立した実測結果としては扱わない。

## 収録ファイル

- 公式Hugging Face配布物はomlab/VLX-Seek-1.5-10B。モデルカードにSafetensors、10B parameters、BF16等の表示あり。推論コードと実行例は別の公式GitHubリポジトリに案内されている。

## 実行条件

- 公式README記載はPython 3.10以降、PyTorch。NVIDIA CUDA GPU、Ascend NPU、またはApple Silicon MPSを推奨し、Linux（CUDA/NPU）とApple Silicon macOSで推論をテストしたとの記載。macOSはrequirements_mac.txtを使い、MPSはmacOSホスト上で利用する。投稿にあるNVIDIA約24GB VRAM／Mac 36GB以上の統一メモリという数値は公式READMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリをcloneし、依存関係を `pip install -r requirements.txt` で導入してから、例えば `python inference.py --model-path omlab/VLX-Seek-1.5-10B --image-path demo/demo_image.jpg --task detection --text "orange; apple"` を実行する。初回実行時にHugging Faceから重みを取得する。検出など候補領域を必要とするタスクでは、bbox-listを指定しない場合、推奨領域検出器のチェックポイントも必要に応じて取得される。

## 変更履歴

- 2026-12-22: 初回登録
