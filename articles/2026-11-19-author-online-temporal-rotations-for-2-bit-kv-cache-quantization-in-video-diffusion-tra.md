---
name: "Online Temporal Rotations for 2 Bit KV-Cache Quantization in Video Diffusion Transformers"
genre: "article"
url: "https://arxiv.org/abs/2611.26334"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "性能値は論文著者の報告であり、独立した再現・実機検証は確認していない。コードや実行条件の詳細もこの確認範囲では未確認。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/CSVisionPapers/status/2125691415648690436"]
fetched_at: "2026-12-29T03:21:33.434134+00:00"
---

# Online Temporal Rotations for 2 Bit KV-Cache Quantization in Video Diffusion Transformers

## テーマ

- 動画拡散Transformerでデノイズ工程をまたいで再利用するkey-value（KV）キャッシュを、2-bit精度で量子化する手法「Temporal Rotation Quantization（TRQ）」を扱う論文。

## 著者の主張

- 著者らは、時間的に隣接するキャッシュベクトルをブロックごとに回転してから量子化するTRQを提案している。回転は2×2平面回転の木として表現し、固定Hadamard変換と組み合わせる。勾配計算やモデル重みの変更なしに動画ごとにオンラインで変換を適合し、推論用の融合Tritonカーネルを提供すると記載。論文要旨では、同じ圧縮条件でVBenchのsubject consistencyがQVGに対しLongCat-Video-13Bで90.38から92.02、HY-WorldPlay-8Bで86.33から87.61に向上したと報告している。

## 裏取り・注意点

- 上記の手法説明と数値はarXiv掲載ページの要旨にある著者らの報告。数値の独立再現や実機での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨、投稿履歴）: https://arxiv.org/abs/2611.26334

## 変更履歴

- 2026-12-29: 初回登録
