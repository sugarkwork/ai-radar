---
name: "MiniMax-H3-AnimateDiff-LoRAs"
genre: "video-gen"
url: "https://huggingface.co/kentskooking/MiniMax-H3-AnimateDiff-LoRAs"
model: "kentskooking/MiniMax-H3-AnimateDiff-LoRAs"
license: "mit"
flags: ["unverified"]
risk_notes: "配布者はV2が写真らしい質感を保つと説明しているが、独立した効果検証は未確認。Ref2VA版の詳細な使用法と調整指針は、モデルカード上で検証中とされている。MiniMax H3基盤チェックポイントの利用には上流Community License Agreementも適用される。"
downloads: 27790
likes: 60
created: "2026-11-22"
updated: "2026-12-25"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/lujunneng/status/2132495704518176936"]
fetched_at: "2026-12-26T15:33:38Z"
---

# MiniMax-H3-AnimateDiff-LoRAs

## 出来ること

- MiniMax H3向けのAnimateDiff系LoRAを配布。モデルカードでは、V2をH3 FL2VAでの文生動画・画像からの動画生成・複数画像間の変形に、General AnimateDiff FLFを始点・終点画像間の動き生成に、Single AnimateDiff Loopを1枚の画像からのループ生成に使う方法を案内している。V2 Ref2VA版も掲載されている。

## 目的・背景

- 配布者は、V2についてMiniMax H3の写真らしい質感を保ちながら変形や動きを加える目的を説明している。これは配布者の説明であり、独立した効果検証は確認していない。

## 収録ファイル

- モデルカードにはAnimateDiff V2 768、AnimateDiff V2 Ref2VA 768、General AnimateDiff FLF 768、Single AnimateDiff Loop 768が掲載されている。V2はH3 FL2VA向け、Ref2VA版はH3 Ref2VA向け。FLFは始点・終点画像を指定し、Loopは開始画像1枚を指定する案内。LoRA重みのライセンスはMIT。

## 実行条件

- ComfyUIでMiniMax H3を利用する構成が案内されている。V2はH3 FL2VAを対象とし、8-step Turboまたは20-step baseの利用が記載されている。INT8 ConvRotまたはNVFP4のH3チェックポイントでは、配布者はComfyUI-MiniMaxH3-ExperimentsのH3ExperimentsBypassLoRAノードを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの推奨値では、V2はI2V/FLF系で強度0.75–0.80とend_sigma=0.60、T2Vで強い動きを狙う場合は1.0–1.5。FLFは始点・終点画像を渡し強度1.0から試す案内で、最大2.0まで言及。Loopは開始画像1枚を使い、元画像の色を保つ目的でプロンプトを空にする案内。これらは配布者による推奨設定。

## 変更履歴

- 2026-12-26: 初回登録
