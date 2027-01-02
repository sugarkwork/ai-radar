---
name: "PHOTON: Hierarchical Autoregressive Modeling for Lightspeed and Memory-Efficient Language Generation"
genre: "article"
url: "https://arxiv.org/abs/2512.20687"
pricing: "free"
pricing_detail: "arXiv上で論文本文を無料閲覧できます。"
signup_required: false
flags: ["unverified"]
risk_notes: "スループット等の数値は論文著者らの実験報告であり、独立検証ではありません。論文の手法を別環境で再現できるかは未確認です。"
type: "link"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2130301880605794600"]
fetched_at: "2027-01-02T02:30:57Z"
---

# PHOTON: Hierarchical Autoregressive Modeling for Lightspeed and Memory-Efficient Language Generation

## 目的

- Transformerの長文脈生成で課題となるprefill計算量と、decode時のKV cache読み書きの負荷に対し、階層型の自己回帰モデルPHOTONを提案する研究論文です。

## 何ができるか

- 論文では、bottom-up encoderでトークン列を低頻度の文脈状態へ圧縮し、top-down decoderで局所的な表現を復元する構成を説明しています。さらに、最も粗い潜在ストリームだけを更新するrecursive generationを提案し、KV cacheの通信量を抑える設計を示しています。著者らは実験で、スループットと品質のトレードオフや長文脈・複数クエリ条件での評価を報告しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 論文本文はarXivで無料閲覧できます。

## 登録の要否

- 論文本文の閲覧に登録は不要です。

## 変更履歴

- 2027-01-02: 初回登録
