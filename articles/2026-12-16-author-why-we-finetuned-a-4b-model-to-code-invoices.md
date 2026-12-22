---
name: "Why we finetuned a 4B model to code invoices"
genre: "article"
url: "https://x.com/i/article/2135192544837578752"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "約80%の移行、Sonnet級の精度、約68%のコスト削減などはMorphikによる報告・推定であり、独立検証されていない。記事は学習データの作成、LoRAによる学習、評価・ルーティング方法を説明しているが、同じ結果を再現できる配布物や全実装条件は確認できない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ArnavAgrawal03/status/2135196374404841912"]
fetched_at: "2026-12-22T04:01:39.309909+00:00"
---

# Why we finetuned a 4B model to code invoices

## テーマ

- Morphikが、請求書の明細化と総勘定元帳（GL）コード割当てに小型モデルを適用した事例を紹介する技術記事。

## 著者の主張

- 著者は、Qwen3.8-Maxのツール操作を含む実行例2,307件を用いてQwen3.5-4BをLoRAで教師ありファインチューニングし、難しいと分類したケースをSonnet 4.6へ回す構成を説明している。記事では、請求書コーディングの推論費用を1件あたり11.85¢から3.77¢へ下げたと推定し、評価結果や費用見積もり用の計算機も示している。これらは著者の報告・推定である。

## 裏取り・注意点

- 記事本文では、モデル間の比較でプロンプト、ツール、検証ロジックを揃え、各請求書についてアップロード日より前の記録だけをツールが参照するようにしたと説明している。費用削減や精度の結果は独立実測ではなく、記事の説明だけでは同じ構成の実用性・再現性を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Morphikの一次資料: https://www.morphik.ai/guides/why-we-finetuned-a-4b-model-to-code-invoices

## 変更履歴

- 2026-12-22: 初回登録
