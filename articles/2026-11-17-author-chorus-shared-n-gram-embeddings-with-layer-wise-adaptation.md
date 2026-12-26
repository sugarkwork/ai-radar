---
name: "Chorus: Shared N-gram Embeddings with Layer-wise Adaptation"
genre: "article"
url: "https://arxiv.org/abs/2611.23386"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "実験結果と効果は著者らの報告。独立した再現・実用環境での検証は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124005392464113910"]
fetched_at: "2026-12-26T09:19:08.294744+00:00"
---

# Chorus: Shared N-gram Embeddings with Layer-wise Adaptation

## テーマ

- Chorusは、言語モデルで使うn-gram埋め込み表を入力と複数の中間層で共有し、各層の隠れ状態に応じた再スケーリングと個別の射影で利用する手法。論文は方式の構成と、既存手法との比較実験を説明する。

## 著者の主張

- 著者らは、比較した設定でChorusがEngram、TN-gram、FactorEngramを上回り、1.2Bパラメータの表で9.6BパラメータのFactorEngramおよびEngramより良い予測結果を得たと報告。また、Emberオプティマイザー使用時にAdamW比で表のオプティマイザー状態メモリを99.2%削減したと報告している。いずれも論文内の実験結果であり、独立実測ではない。

## 裏取り・注意点

- 論文の公開ページで題名、著者、提出日を確認。具体的な方式と実験条件・結果は論文本文に記載されている。著者らの主張と第三者による再現確認は区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.23386

## 変更履歴

- 2026-12-26: 初回登録
