---
name: "Kandinsky ImageSR 2.0"
genre: "image-gen"
url: "https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0"
model: "kandinskylab/Kandinsky-ImageSR-2.0"
license: "mit"
downloads: 17743
likes: 1502
created: "2026-11-24"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "投稿記載の2.78秒・7.80秒・37.5秒は、現行モデルカードの計測値と一致しない。公式カードでは1024²入力の×2が2.86秒、×4が7.96秒、2048²入力から8192²へのコンパイル済みBF16実行が単一H100で19.56秒とされる。投稿値の条件・版は確認できないため、投稿値を掲載根拠として扱わない。モデルカードの速度は作者公表値で独立再測定ではない。"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/mapte_fireball/status/2125812509521424440"]
fetched_at: "2026-12-30T14:00:00+00:00"
---

# Kandinsky ImageSR 2.0

## 出来ること

- 画像の原寸強化（×1）および×2・×4の超解像に対応するDiffusersモデル。公式資料は、BF16 transformerに事前計算済みのzero-text conditioningと26 timestep分のvisual modulationを含むと説明している。H100 80GBでの作者公表計測は、1024×1024入力で×2が2.86秒、×4が7.96秒（いずれもeager、3回のウォーム実行の中央値）。投稿の数値とは一致しない。

## 目的・背景

- 1つのtransformerで原寸強化と複数倍率の拡大を行う画像超解像モデルとして公開。公式READMEでは出力を1024px単位のタイルで処理し、重なりを境界対応Hanning窓でブレンドすると説明している。

## 収録ファイル

- Hugging FaceモデルページでDiffusers bundleを配布。BF16 transformerは公式説明で7.39 GiB。transformerとpipelineはMIT、同梱VAEはApache-2.0のFLUX.1-schnell由来と記載。

## 実行条件

- 公式手順はCUDA向けPyTorchを先に導入し、kandinsky-image-sr runtimeをインストールする構成。GitHub READMEはDiffusers 0.41以上を要求。モデルカードの例はtorch.bfloat16とCUDAを使用する。GPU・PyTorch・CUDA構成により実行速度や利用可能なdtypeが異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では `KandinskyImageSRPipeline.from_pretrained("kandinskylab/Kandinsky-ImageSR-2.0", dtype=torch.bfloat16).to("cuda")` でロードし、`pipe("input.png", upscale_factor=4, creativity=4).images[0]` を実行して画像を保存する。creativityは各倍率で0〜8、既定値は4。

## 変更履歴

- 2026-12-30: 初回登録
