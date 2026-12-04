---
name: "Latent Sparse Attention: Towards Subquadratic Ultra-Long Context Attention"
genre: "article"
url: "https://arxiv.org/abs/2610.42147"
published: "2026-10-30"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/support_huihui/status/2117797804588605838"]
fetched_at: "2026-11-29T09:22:43.139080+00:00"
---

# Latent Sparse Attention: Towards Subquadratic Ultra-Long Context Attention

## テーマ

- Latent Sparse Attention（LSA）は、学習した潜在空間でキーを階層的にクラスタ化し、各クエリが全キーではなくクラスタを評価して参照先を選ぶ注意機構。事前学習済みモデルへ蒸留して適用するD-LSAと、次トークン損失で学習するN-LSAを提案する。

## 著者の主張

- 論文は、GLM-5.3-FLASH上の10Mトークン評価で、D-LSAが元の疎注意に対して注意層のprefillを最大22.7倍、decodeを4.6倍高速化し、同じモデルの全注意との比較ではそれぞれ72.4倍、42.5倍と報告する。N-LSAは128kトークンで全注意と同程度の精度を保ち、層あたりの学習を1.6倍高速化したと報告する。

## 裏取り・注意点

- 数値は論文著者による評価報告で、独立した実測ではない。公式リポジトリには評価・再現手順、配布マップの案内、SGLangを使ったサービング手順がある。READMEによると論文の測定環境はNVIDIA H200で、サービングには対応するSGLang forkやモデル別の蒸留マップが必要。インストール要件はPython 3.12とuv 0.10以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2610.42147
公式コード・導入・再現手順: https://github.com/Prefrontal-AI/latent-sparse-attention

## 変更履歴

- 2026-12-04: 初回登録
