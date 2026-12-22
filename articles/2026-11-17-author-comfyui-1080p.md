---
name: "ComfyUIで低解像度の下書きから1080pアニメ動画へ仕上げるワークフロー"
genre: "video-gen"
url: "https://note.com/ai_hakase/n/n76e8064494e6"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "約4倍の高速化（RTX 5090で5秒動画が約500秒から約120秒）、動きや音声の保持、画質向上は記事中の作者報告・説明であり、独立した実測や再現性は未確認です。具体的な配布ファイルと詳細手順は会員向けとされ、今回取得できた公開本文では内容を確認できません。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122649783756099812"]
fetched_at: "2026-12-22T22:12:32.778682+00:00"
---

# ComfyUIで低解像度の下書きから1080pアニメ動画へ仕上げるワークフロー

## テーマ

- ComfyUIでアニメ動画を生成し、低解像度で構図・動き・演技・音声を決めてから、アップスケールと1ステップの描き直しで1920×1088に仕上げるワークフローを紹介する記事。

## 著者の主張

- 作者は、RTX 5090で5秒・1920×1088の動画を約500秒から約120秒に短縮できたと報告しています。また、下書きの構図・カメラの動き・ポーズ・音声を仕上げに保ち、速い動きの崩れを検出して修正する仕組みを説明しています。これらは記事中の作者による説明・報告です。

## 裏取り・注意点

- 公開本文には利用の概略と導入案内があります。ローカル利用ではワークフローファイルを使い、セットアップで問題があればipynbを参照、RunPod利用ではワークフローファイルとRunPod用ipynbを使うと記載されています。記事は続きの説明・ファイル配布を会員向けとしており、配布物や詳細なセットアップ手順は確認できていません。速度・品質・再現性は独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者本人のNote記事](https://note.com/ai_hakase/n/n76e8064494e6)（2026-11-17公開）。記事が関連資料として挙げる[ComfyUI-H3-RelayHires](https://github.com/tazmannner/ComfyUI-H3-RelayHires)、[ComfyUI-H3-FastDerope](https://github.com/tazmannner/ComfyUI-H3-FastDerope)、[ComfyUI-MAINodes](https://github.com/matlowai/ComfyUI-MAINodes)、[taehv](https://github.com/madebyollin/taehv)、[MiniMax-H3モデルカード](https://huggingface.co/Comfy-Org/MiniMax-H3)、[Pika H3 Flexモデルカード](https://huggingface.co/Pika-Labs/Pika-H3-Flex)。これらは記事内で紹介されている関連資料であり、記事の主張の独立した実証とは扱っていません。

## 変更履歴

- 2026-12-22: 初回登録
