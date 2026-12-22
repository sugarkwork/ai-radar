---
name: "Mistral 5 Nano Basalt"
genre: "model-serving"
url: "https://huggingface.co/jesdga/Mistral-5-Nano-Basalt"
model: "jesdga/Mistral-5-Nano-Basalt"
license: "other"
flags: ["unverified"]
risk_notes: "投稿にある16GB VRAM構成とエキスパート約47GBという内訳は、確認した公式ガイドの5060 Ti単独測定では明記されていない。速度は配布者の測定値で、構成や出力内容に依存する。"
downloads: 734675
likes: 326
created: "2026-12-17"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134119656097198350"]
fetched_at: "2026-12-22T15:01:48Z"
---

# Mistral 5 Nano Basalt

## 出来ること

- 配布元によると、95BパラメータのMistral 5 Nano PreviewをBasaltで実行するための重み。テキスト、画像入力、ツール呼び出し、MTPによる投機的デコードに対応する。速度は測定環境と出力内容に依存する。

## 目的・背景

- MoEのエキスパート重みをVRAMとシステムRAMに配置して推論するモデルパック。公式ガイドのRTX 5060 Ti単独測定では、MTP有効時に会話80、構造化出力143、文章79 tok/sと報告されている。配布者による測定値。

## 収録ファイル

- Mistral-5-Nano-Preview-MXFP4.basalt（59.2 GB）。重み、トークナイザー、チャット形式、画像エンコーダー、MTPブロックを収録。重みの利用条件はMistral 5 Ecosystem Open-Weight License。

## 実行条件

- Basalt 0.9.0以降が必要。READMEはLinux x86-64（AVX2）またはWindows x64のBlackwell GPU、R580以降のドライバー、CUDA 13またはcuBLASを案内している。モデルカードは32 GB Blackwell GPU構成でファイルサイズ程度のシステムRAMを目安とする。商用ライセンスはModel-as-a-Service事業と売上10億米ドル超の組織に必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ガイドでは hf download jesdga/Mistral-5-Nano-Basalt Mistral-5-Nano-Preview-MXFP4.basalt --local-dir models で取得する。画像入力を使う場合は basalt serve models/Mistral-5-Nano-Preview-MXFP4.basalt --vision dynamic で起動する。MTPは既定で有効。--spec 0 で無効化できる。

## 変更履歴

- 2026-12-22: 初回登録
