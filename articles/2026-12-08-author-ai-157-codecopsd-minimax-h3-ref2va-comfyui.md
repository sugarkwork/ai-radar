---
name: "生成AI研究室(157) CodecOPSD——MiniMax H3 Ref2VAの参照トークン削減とComfyUI設定・性能報告"
genre: "article"
url: "https://make-profit.net/2026/12/06/genai-lab-157-codecopsd-h3-ref2va-h264-codec-pruning-drops-70pct-condition-tokens-1-87x-denoising-up-to-8-4x-comfyui-two-nodes-rtx-5060-ti-16gb-1452s-to-349s-4-2x-5090-317-to-95s-lora-2-6gb-self-disti/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "8GB GPUの実行値は記事が引用する投稿者本人の報告で、独立実測ではありません。公式のCodecOPSD consumer GPU要件はLinux x86_64・NVIDIA GPU 12GB以上であり、8GB構成はその記載範囲外です。記事のComfyUI向け12GB以上の記述も、構成や版によって結果が変わるため一律の動作保証とは扱えません。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Phantom_202601/status/2130042458172207563"]
fetched_at: "2027-01-02T06:53:23.335964+00:00"
---

# 生成AI研究室(157) CodecOPSD——MiniMax H3 Ref2VAの参照トークン削減とComfyUI設定・性能報告

## テーマ

- MiniMax H3 Ref2VAで参照画像・動画を使う際の条件トークン削減手法CodecOPSDと、ComfyUIでの組み込み方、作者が示した処理時間・必要構成を紹介する記事。

## 著者の主張

- 記事は、H.264再符号化で動きベクトルにも残差にもビットを使わない参照領域のトークンを除き、残るトークンをCodecOPSD LoRAで補う仕組みを説明しています。ComfyUIでは参照処理ノードを置き換え、CodecOPSD LoRAを追加する手順を掲載。記事内の速度・VRAM値は作者側の報告として記載され、8GB構成の値は引用投稿者本人の報告です。これらは独立した再測定結果ではありません。

## 裏取り・注意点

- CodecOPSD作者のComfyUI READMEには、標準テンプレートの参照ノードをCodecOPSD対応ノードへ置き換え、LoRAを追加する方法、例示ワークフロー、設定と作者側のGPU別計測が掲載されています。作者のconsumer GPU文書はLinux x86_64・NVIDIA GPU 12GB以上を要件として挙げています。記事はComfyUI版についてWindows/Linuxおよび12GB以上の構成を説明し、8GB実行は別投稿者の報告として追記しています。8GBでの再現性や記事中の性能値の独立確認は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・解説・引用された投稿者報告）: https://make-profit.net/2026/12/06/genai-lab-157-codecopsd-h3-ref2va-h264-codec-pruning-drops-70pct-condition-tokens-1-87x-denoising-up-to-8-4x-comfyui-two-nodes-rtx-5060-ti-16gb-1452s-to-349s-4-2x-5090-317-to-95s-lora-2-6gb-self-disti/
CodecOPSD作者のComfyUI README: https://github.com/Kiteretsu77/CodecOPSD/blob/main/comfyui/README_H3_Ref2VA.md
CodecOPSD作者のconsumer GPU要件: https://github.com/Kiteretsu77/CodecOPSD/blob/main/docs/consumer_gpus.md
ComfyUI公式MiniMax H3ガイド: https://github.com/Comfy-Org/docs/blob/main/tutorials/video/minimax/minimax-h3.mdx

## 変更履歴

- 2027-01-02: 初回登録
