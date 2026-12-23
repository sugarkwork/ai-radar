---
name: "SnapRef-Moss-v4"
genre: "image-gen"
url: "https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4"
model: "0ppxnhximxr/SnapRef-Moss-v4"
license: "apache-2.0"
downloads: 0
likes: 33
created: "2026-12-22"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135510997423337854"]
fetched_at: "2026-12-23T06:49:47.183740+00:00"
---

# SnapRef-Moss-v4

## 出来ること

- 作者のモデルカードでは、MOSS-Image Base向けの参照画像アダプターとして、同一キャラクターの複数ビュー、複数キャラクター、キャラクター参照と画風参照の併用、画風参照を扱うと説明されている。4モードはSnapRef Mossノードで利用する。これは作者の説明であり、独立した性能評価ではない。

## 目的・背景

- 作者は、キャラクターの外見や画風を参照画像から指定し、MOSS-Imageで生成する用途として公開している。

## 収録ファイル

- FP32重み snapref_moss_v4.safetensors（約2.91 GB）、FP8重み snapref_moss_v4_fp8.safetensors（約740 MB）、ComfyUIノードとワークフローのZIPが案内されている。作者の説明ではFP8重みは読み込み時にBF16へ復元される。FP8版は保存・取得サイズが小さいが、同じseedでも細部が異なる場合がある。

## 実行条件

- 作者のREADMEはComfyUI 0.43.0以降とMOSS-Image Baseファイルを要求している。標準LoRAローダーではなくSnapRef Mossノードを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のREADMEに沿った手順：1) 選んだアダプターを ComfyUI/models/snapref_moss/ に置く。2) ZIP内の ComfyUI-SnapRef-Moss フォルダーを ComfyUI/custom_nodes/ にコピーし、古いMossノードがあれば移動して重複を避ける。3) ComfyUIを再起動してブラウザーを更新する。4) ZIP内の workflows/snapref_moss_v4.json を開き、ダウンロードしたアダプターを選んで参照画像を指定する。作者は、同一人物の複数ビューにはSame character、2〜4人にはSeparate charactersを使い、人数や各人物の位置・動作をプロンプトで説明する方法も案内している。実用・再現性は未確認。

## 変更履歴

- 2026-12-23: 初回登録
