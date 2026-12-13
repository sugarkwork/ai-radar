---
name: "SelfIE: Self-Interpretation of Large Language Model Embeddings"
genre: "article"
url: "https://arxiv.org/html/2403.10949v2"
published: "2024-03-16"
flags: ["unverified"]
risk_notes: "論文に記載された実験結果・効果は著者らの報告であり、独立した実測として確認したものではない。"
type: "article"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ai_hakase_/status/2121456595821367691"]
fetched_at: "2026-12-13T15:23:36.591891+00:00"
---

# SelfIE: Self-Interpretation of Large Language Model Embeddings

## テーマ

- SelfIEは、大規模言語モデル（LLM）の隠れ表現を自然言語で解釈する方法と、その解釈を使ってモデルの挙動を制御する方法を扱う研究論文。

## 著者の主張

- 著者らは、対象LLMの隠れ表現を取り出し、解釈用のプロンプト中のプレースホルダー位置にその表現を挿入した別の順伝播を行い、次トークンを繰り返し生成して説明文を得る方法を提案している。さらに、隠れ表現の解釈を手がかりに特定層を更新するSupervised Controlと、解釈文に対する評価者の報酬を使うReinforcement Controlを説明している。論文では、プロンプトインジェクションへの応答率を84.66%低減したと著者らが報告している。

## 裏取り・注意点

- 手法の説明と実験結果は論文本文で確認できる。84.66%の低減を含む結果は著者らの報告として扱い、独立検証済みとはみなさない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（v2）。公開記録の初回提出日は2024-03-16、対象版の改訂日は2024-03-26。

## 変更履歴

- 2026-12-13: 初回登録
