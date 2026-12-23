---
name: "Frontier Pre-training at Microsoft AI"
genre: "article"
url: "https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "掲載された手法と性能値はMicrosoft AIによる報告で、独立検証は未確認。記事は大規模学習環境の手法を説明しており、同じ結果の実用性や再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2122780519998050511"]
fetched_at: "2026-12-23T05:42:19.823166+00:00"
---

# Frontier Pre-training at Microsoft AI

## テーマ

- Microsoft AIによるMAI Base 2の事前学習手法の解説。スケーリングラダーとハイパーパラメータのスケーリング則、MoEの実装最適化、学習データの処理について述べている。

## 著者の主張

- Microsoft AIは、MAI Base 2を80Bのアクティブパラメータと2.8Tの総パラメータを持つMoEモデルと説明し、16,000基のGB200 GPUで38日間学習したと報告している。技術的な手順として、学習トークン数/アクティブパラメータ数を一定にした異なる規模のモデル群でスケーリングラダーを組む方法、学習率とweight decayを連動させた探索、モデル規模・TPP・学習ステップに基づくスケーリング則の推定、全層MoEのためのルーティング・通信・メモリ利用の最適化を記載している。記事内の効率や評価結果はMicrosoft AIの報告値。

## 裏取り・注意点

- 公式記事に方法の説明と記事公開日がある。記載された手法や性能値の独立検証、記事の設定を用いた再現は確認していない。記事は大規模な社内学習環境を対象としており、他の環境での実用性や再現性は未確認。元投稿にある7モデル、比較性能、価格の主張をこの記事が裏付けるものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Microsoft AI Team, “Frontier Pre-training at Microsoft AI,” Microsoft AI, 2026-10-15. https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/

## 変更履歴

- 2026-12-23: 初回登録
