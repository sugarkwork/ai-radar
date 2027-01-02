---
name: "GigaChat 4: Technical Report"
genre: "article"
url: "https://giga.chat/blog/en/posts/gigachat-4-tech-report"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "評価値は開発チームが報告した結果であり、独立検証済みの順位ではない。投稿文にある37Bモデルの仕様・ライセンスやGGUF配布形式は、この技術報告では確認していない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126443450224808291"]
fetched_at: "2027-01-02T01:00:39.318355+00:00"
---

# GigaChat 4: Technical Report

## テーマ

- GigaChat 4のアーキテクチャ、事前学習と後学習、100万トークン文脈への拡張、推論最適化、評価プロトコルを説明する公式技術報告。

## 著者の主張

- 著者は、GigaChat 4を総708B・活性化41BのMoEモデルとし、ネイティブ最大文脈長を1,048,576トークンと報告している。Gated DeltaNetとMLAを組み合わせ、長文脈処理ではMLA層にDeepSeek Sparse Attentionを適用する構成、学習レシピや推論最適化、Reasoning／Instant各モードの評価方法を記載。ReasoningモードのTerminal-Bench 2.0結果として71.26%を報告している。

## 裏取り・注意点

- 仕様、手法、評価値は公式技術報告に記載された開発者側の説明として確認できる。ベンチマーク値は報告元の評価プロトコルによる結果で、独立した実測や第三者検証を示すものではない。投稿文に記載された37B版の詳細、両版共通の機能範囲、配布形式およびライセンスは本記事の確認範囲外。実利用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GigaChat公式技術報告: https://giga.chat/blog/en/posts/gigachat-4-tech-report

## 変更履歴

- 2027-01-02: 初回登録
