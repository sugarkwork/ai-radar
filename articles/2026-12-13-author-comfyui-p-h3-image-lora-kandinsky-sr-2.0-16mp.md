---
name: "〖キャラが別人にならない〗ローカルもクラウドも今いちばんイケてる画像編集！ComfyUI×P-H3-Image＋一貫性LoRAで顔も服も保ち、Kandinsky SR 2.0で約16MPまで拡大"
genre: "article"
url: "https://note.com/ai_hakase/n/n3fe90bb5766f"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "記事中で紹介されるワークフロー、Runpodテンプレート、詳細な使い方はメンバー限定部分にあり、今回確認できた公開本文だけではその配布内容や再現性を確認できない。記事の作例・効果は著者の説明で、独立実測ではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132003753297334425"]
fetched_at: "2026-12-27T03:58:05.795216+00:00"
---

# 〖キャラが別人にならない〗ローカルもクラウドも今いちばんイケてる画像編集！ComfyUI×P-H3-Image＋一貫性LoRAで顔も服も保ち、Kandinsky SR 2.0で約16MPまで拡大

## テーマ

- ComfyUIでMiniMax H3系の画像編集モデル、参照忠実度を高めるLoRA、Kandinsky SR 2.0を組み合わせる画像編集ワークフローを紹介する記事。著者は、参照画像からキャラクターの正面・斜め・横・後ろのシートを作る例や、背景差し替え例を掲載している。

## 著者の主張

- 著者は、一貫性LoRAにより指示していない顔や服などの変化を抑えやすくし、Kandinsky SR 2.0で約16MPまで拡大できると説明。日本語で指示した作例も紹介している。これは記事の著者による説明・作例であり、独立した性能検証ではない。

## 裏取り・注意点

- 記事は2026-12-13公開。公開部分には構成要素と作例の概要があり、具体的な配布ワークフローや起動テンプレート、使い方の詳細はメンバー限定と記載されている。LoRA配布元はMiniMax H3 Image向けの画像編集用LoRAと説明し、ComfyUIの標準LoRA loaderで読み込む手順、推奨チェックポイントH3_Image_Fidelity_E10.safetensors、開始強度1.0を掲載している。また配布者自身が、参照忠実度は保証されず、未知の角度は推定となり、公開は定性的なA/B比較に基づく実験的リリースと明記している。記事が指すP-H3-Imageと、MiniMax公式H3-Image本体は別の配布ページであるため、仕様を混同しないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://note.com/ai_hakase/n/n3fe90bb5766f
LoRA配布ページ（推奨設定・使用方法・制限）: https://huggingface.co/banyenbkk/H3_Image_Reference_Fidelity
P-Image-OSS配布ページ（仕様・必要GPUメモリ・ライセンス条件）: https://huggingface.co/PrunaAI/P-Image-OSS
MiniMax H3 Image公式配布ページ: https://huggingface.co/MiniMaxAI/MiniMax-H3-Image

## 変更履歴

- 2026-12-27: 初回登録
