---
name: "DopeRef: MiniMax H3のFL2VAとRef2VAを継いだ混成LoRAの構成とComfyUIでの使用手順"
genre: "video-gen"
url: "https://make-profit.net/2026/12/13/genai-lab-187-doperef-minimax-h3-fl2va-ref2va-hybrid-now-as-3-95gb-lora-diff-loraloadermodelonly-on-pruned-fl2va-keeps-fl2va-motion-adds-picture-video-reference-less-fast-motion-ghosting-99-tensors-re/"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "残像・破綻の低減は配布者による同seed比較の報告で、数値評価は示されていない。記事の著者も未検証としており、参照追従の程度を含む効果は独立に確認されていない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131916964046250103"]
fetched_at: "2026-12-27T06:30:21.667606+00:00"
---

# DopeRef: MiniMax H3のFL2VAとRef2VAを継いだ混成LoRAの構成とComfyUIでの使用手順

## テーマ

- MiniMax H3のFL2VAを土台にRef2VA由来の参照条件付けなどを組み合わせたDopeRefについて、構成、差分LoRAの形式、ComfyUIでの適用方法を整理した技術記事。

## 著者の主張

- 記事では、blocks.0〜24とvideo_patch_projをFL2VAのまま保ち、Ref2VA由来のtoken_refiner／condition_proj、後半blocksのadaln_proj、blocks.35〜49のattention差分を組み合わせた99テンソルの構成と説明している。3.95GBの差分LoRAは、ComfyUIのUNETLoaderでpruned FL2VAを読み、標準LoraLoaderModelOnlyで強度1.0を指定して適用する手順。作者の説明では独自ノードは不要。

## 裏取り・注意点

- 記事の公開日は2026-12-13。配布者CCP6のHugging Faceモデルカードにも、pruned FL2VA上でのLoraLoaderModelOnly適用手順、必要なベース形式、99個の差分、同seed比較の条件が記載されている。配布者は比較で高速動作時の折れ目状アーティファクトが軽減したと報告しているが、数値評価はなく、これは独立実測ではない。記事著者も未検証と記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://make-profit.net/2026/12/13/genai-lab-187-doperef-minimax-h3-fl2va-ref2va-hybrid-now-as-3-95gb-lora-diff-loraloadermodelonly-on-pruned-fl2va-keeps-fl2va-motion-adds-picture-video-reference-less-fast-motion-ghosting-99-tensors-re/
配布者のモデルカード／README: https://huggingface.co/CCP6/DopeRef

## 変更履歴

- 2026-12-27: 初回登録
