---
name: "Recall at 950K Tokens: Qwen4-35B-A3B Finds Facts but Misses Callers"
genre: "eval"
url: "https://doug.sh/research/qwen4-long-prompt-recall/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "数値は著者が記事で報告した結果で、独立した再現確認はしていない。質問セット、プロンプト、回答データは公開されていないと記事に記載されている。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131889845194695031"]
fetched_at: "2026-12-27T06:53:22.274461+00:00"
---

# Recall at 950K Tokens: Qwen4-35B-A3B Finds Facts but Misses Callers

## テーマ

- Qwen4-35B-A3Bを使い、最大約950Kトークンのコードや文章を含むプロンプトで、単一事実の検索、関数の呼び出し元一覧などのタスクを評価した記事。

## 著者の主張

- 著者の報告では、950Kトークンのプロンプトで単一事実の検索は478件中462件正解。一方、関数の呼び出し元を漏れなく列挙するタスクでは、Temporalで正答率が短いプロンプトより29.8ポイント低下し、PostgreSQLでは18.5ポイント低下した。検索結果の行を質問直前に加えると、呼び出し元の再現率が改善した例も報告している。評価はQwen4-35B-A3Bのint8構成、radiance 2.5.0、特定のコードベースと設定に基づく。

## 裏取り・注意点

- 記事に記載された実験設定では、短いプロンプトと長いプロンプトに同じ質問を与え、コード上の正解は各言語のツールで作成したインデックスと照合している。結果は著者の実験報告であり、別環境での再現性は確認していない。質問セット、プロンプト、回答データは公開されていないと記事に記載されているため、第三者が同じ評価を再現するための材料には制約がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Doug Calobrisi, “Recall at 950K Tokens: Qwen4-35B-A3B Finds Facts but Misses Callers” (2026-12-11)。記事本文に実験の設定、評価方法、結果、限界、データ公開状況を記載。

## 変更履歴

- 2026-12-27: 初回登録
