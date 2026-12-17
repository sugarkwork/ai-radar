---
name: "LittleBit-2: Maximizing the Spectral Energy Gain in Sub-1-Bit LLMs via Latent Geometry Alignment"
genre: "article"
url: "https://arxiv.org/abs/2603.00042"
published: "2026-02-09"
flags: ["unverified"]
risk_notes: "論文は手法の初期化アルゴリズムを示し、Llama-2 7B/13BおよびLlama-3 8Bでの評価を報告しているが、家電・センサー等での実機推論や実用性を実証するものではない。効率的な推論カーネルや一般の端末での速度・メモリ実用性は確認されていない。"
type: "article"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/BrianRoemmele/status/2132984373666623995"]
fetched_at: "2026-12-17T04:30:12.115381+00:00"
---

# LittleBit-2: Maximizing the Spectral Energy Gain in Sub-1-Bit LLMs via Latent Geometry Alignment

## テーマ

- LittleBit-2は、LLM重みを低ランクの二値潜在因子に分解し、因子の潜在幾何を整列させてサブ1ビット級の圧縮を狙う手法。論文はLlama-2およびLlama-3での実験を報告している。

## 著者の主張

- 著者らは、標準的な特異ベクトルの分布が二値化に不利なため、Internal Latent RotationとJoint Iterative Quantization（Joint-ITQ）で因子を二値超立方体に整列させると説明する。論文の初期化手順は、重み行列Wの切り詰めSVDからランクrの因子を作成し、因子を連結して直交回転Rを初期化、反復ごとにB=sign(ZR)で二値化し、BᵀZのSVDからRを更新する。その回転を因子に適用し、絶対値行列のランク1分解からスケールを抽出する。著者らの表では1 bpp時にLlama-3 8BのperplexityがLittleBitの16.30から11.53、0.55 bpp時には18.47から14.01となっている。これらは論文著者の評価報告である。

## 裏取り・注意点

- 手順と数値は論文本文・付録に記載された著者報告として確認した。論文は重み圧縮・ベンチマーク結果を扱っており、電子レンジ等の機器上での実機推論や一般端末での実用性を確認した証拠ではない。推論効率には因子化乗算を扱うカーネルが関係するため、機器上での動作・速度・運用条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（HTML本文、初版投稿日 2026-02-09）：https://arxiv.org/abs/2603.00042 ／ https://arxiv.org/html/2603.00042v2

## 変更履歴

- 2026-12-17: 初回登録
