---
name: "Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation"
genre: "article"
url: "https://arxiv.org/abs/2612.45446"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "速度・品質の数値は論文著者らの実験報告であり、独立した再現確認ではない。本文で確認できる主な数値はNVIDIA B300での結果で、他GPUやComfyUIカスタムノードのLinux限定条件はこの論文ページから確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mapte_fireball/status/2138807531300688136"]
fetched_at: "2027-01-01T07:40:06.190294+00:00"
---

# Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation

## テーマ

- 動画生成のDiffusion Transformerで長系列attentionの計算負荷を抑える、疎化と4-bit量子化を協調させる手法Sol-Attn2の研究論文。

## 著者の主張

- 著者らは、1回のonline-softmax処理でkey blockを選択・非選択に分け、選択blockには4-bit attention、非選択blockにはcentroid近似を適用し、NVFP4確率への変換でsoftmaxの特殊関数処理も減らすと説明している。論文の要旨では、NVIDIA B300上で80%疎化した10秒MiniMax H3動画生成についてattention処理8.3倍、生成全体1.62～2.05倍、2K動画refinement 3.32倍、4K画像編集1.38倍の高速化を報告している。品質を保ったという記述も著者らの報告。

## 裏取り・注意点

- arXivの論文要旨と提出日を確認。性能値は論文内の著者実験として扱い、独立実測とは区別する。投稿中の18.1倍はattention処理の値で、生成全体の倍率ではない。論文ページからはComfyUIカスタムノードの対応OS、導入手順、他GPUでの動作条件を確認できないため、これらは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（要旨・提出日）: https://arxiv.org/abs/2612.45446

## 変更履歴

- 2027-01-01: 初回登録
