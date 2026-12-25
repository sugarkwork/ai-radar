---
name: "Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent"
genre: "eval"
url: "https://arxiv.org/abs/2612.40356"
published: "2026-12-24"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136364730453225484"]
fetched_at: "2026-12-25T08:24:46.038898+00:00"
---

# Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent

## テーマ

- 会話型旅行エージェントの設計と評価。LLMに意図理解と応答生成を担わせ、通貨、合計、検索フィルター、保存状態などは型付きデータに基づくコードで処理する構成を紹介する。記録済みデータによるオフラインテスト、固定の正解ケース、ペルソナによる模擬会話、実会話の採点という4層の評価方法を扱う。

## 著者の主張

- Anantharaman Janakiramanは、Expedia Groupでの社内パイロットについて報告する。ツール呼び出しの引数検証、保存済み候補の除外、価格・距離によるコードでの順位付けなどを例示。修正308件の80%がコードのみ、2%が指示文のみの変更だったと報告する。8日間の模擬会話696件では、判定モデルの指摘223件のうちレビューで121件を不具合と認定し、65件が本番に反映されたとしている。

## 裏取り・注意点

- unverified。設計と数値は著者による報告であり、実用性・再現性は独立確認していない。論文では、判定モデルに渡す証拠の欠落、古い日付のテスト、レート制限による空応答が採点を歪めた事例も説明する。模擬会話は音声や画面操作を試しておらず、修正後の会話を再実行して確認した件数でもない。内部リポジトリの集計を独立検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv書誌・公開日 https://arxiv.org/abs/2612.40356
論文全文 v1 https://arxiv.org/html/2612.40356v1 （特にIII、IV、V、VI、IX節）

## 変更履歴

- 2026-12-25: 初回登録
