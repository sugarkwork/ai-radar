---
name: "Before Words: Path Signatures for Pre-Generation Error Prediction in Language Models"
genre: "article"
url: "https://arxiv.org/abs/2612.46864"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "著者らは3モデル・3つのクローズドブック質問応答データセットでの評価結果を報告している。実用環境での再現性や有効性は独立に確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138331963912028364"]
fetched_at: "2026-12-30T21:31:09.429036+00:00"
---

# Before Words: Path Signatures for Pre-Generation Error Prediction in Language Models

## テーマ

- 言語モデルが回答を生成する前に、誤答リスクを推定する手法「Before Words」を提案する論文。

## 著者の主張

- 著者らは、プロンプト最終トークンの隠れ状態をTransformer層ごとに追い、その更新列をpath signatureで表現し、小規模分類器で回答の正誤を予測すると説明している。3つの言語モデルと3つのクローズドブック質問応答データセットの全9設定で、4つのベースライン中の最良手法より平均テストAUROCが高く、平均差は0.0124だったと報告している。

## 裏取り・注意点

- arXiv掲載の要旨と投稿履歴で論文の内容および2026-12-29の提出日を確認した。性能値は著者らの論文中の報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.46864

## 変更履歴

- 2026-12-30: 初回登録
