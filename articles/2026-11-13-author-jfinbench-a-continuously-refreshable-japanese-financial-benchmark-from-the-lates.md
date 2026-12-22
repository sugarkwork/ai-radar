---
name: "JFinBench: A Continuously Refreshable Japanese Financial Benchmark from the Latest Certification Exams"
genre: "article"
url: "https://arxiv.org/abs/2611.18130"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "評価結果と構築時間は論文著者らの報告であり、独立した再現・実測は確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SakanaAILabs/status/2122251724564070518"]
fetched_at: "2026-12-21T19:10:20.657834+00:00"
---

# JFinBench: A Continuously Refreshable Japanese Financial Benchmark from the Latest Certification Exams

## テーマ

- 日本の金融資格試験を用いた日本語LLMベンチマークJFinBenchと、試験問題を更新可能なベンチマークへ変換するhuman-in-the-loop agentic pipelineを紹介する論文。

## 著者の主張

- 論文によると、JFinBenchは2026年版の6試験からなる321問で、選択式、計算・記入式、論述式、画像依存問題を含む。構築では、VLMで試験PDFをレイアウトを保ったMarkdownへ転記し、コーディングエージェントが試験ごとの変換コードと検証ページを作成し、人間が全問を原本と照合してフィードバックする。著者らは検証を合計約12時間で行ったと報告する。論文では12モデルを評価し、ツールありでは全モデルのスコアが向上したと報告している。これらは著者らの説明・評価結果である。

## 裏取り・注意点

- arXivの論文ページで著者名、要旨、投稿日を確認。Sakana AIの紹介記事でも、6試験・321問、構築手順、約12時間の検証という説明を確認した。論文ページはデータセット、評価コード、構築パイプラインを公開すると述べるが、本登録対象は指定された論文記事。性能差や作業時間について独立した再現・実測は確認していない。

対応言語: 日本語の金融資格試験を用いた日本語ベンチマーク。論文要旨は日本の金融制度に関するベンチマークと説明する。（出典: https://arxiv.org/abs/2611.18130）
日本語対応: 対象ベンチマークは日本語の金融資格試験を用いる。日本語問題を評価対象とすることは確認できるが、各評価モデルの日本語対応範囲一般を示すものではない。（出典: https://arxiv.org/abs/2611.18130）

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2611.18130
著者による紹介記事: https://sakana.ai/jfinbench/

## 変更履歴

- 2026-12-22: 初回登録
