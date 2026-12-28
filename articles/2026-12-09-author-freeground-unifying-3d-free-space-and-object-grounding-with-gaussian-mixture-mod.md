---
name: "FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models"
genre: "article"
url: "https://arxiv.org/abs/2612.14271"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "評価値は著者らが論文で報告したベンチマーク結果であり、独立実測・再現結果ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131086545197363214"]
fetched_at: "2026-12-27T23:49:51.231152+00:00"
---

# FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models

## テーマ

- FreeGroundは、複数視点のRGB画像と自然言語の問い合わせから、3Dの自由空間、表面、物体の位置を連続密度として推定する研究。出力に3Dガウス混合モデルを使い、複数の候補領域や曖昧さも表現する。

## 著者の主張

- 著者らはQwen3-VLを基盤に、凍結した幾何モデルPi3Xの特徴を統合し、ガウス混合を予測するデコーダを構成したと説明している。論文記載の評価では、FreeGroundQA-testの自由空間接地でFreeGround-5BがJSD≤0.6の精度65.9%を示し、ツール利用ありの最良エージェント43.7%を22.2ポイント上回った。またScanReferで、物体候補提案を使わずRGB入力によるIoU 0.25の精度63.5%を報告している。これらは著者らの実験報告。

## 裏取り・注意点

- arXiv掲載の論文本文でモデル構成、データ生成、評価設定および数値を確認。FreeGroundQAは注釈付き3Dスキャンから作成した320万件の質問・密度ペアと記載されている。ここで確認した結果は論文内の評価であり、独立した再現や実環境での有用性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・概要・提出履歴: https://arxiv.org/abs/2612.14271

## 変更履歴

- 2026-12-28: 初回登録
