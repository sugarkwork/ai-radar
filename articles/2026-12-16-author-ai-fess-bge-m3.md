---
name: "過去の見積と技術資料を AI に聞ける社内検索｜全文検索 Fess と bge-m3 を混ぜて、言い換えにも型番にも当てる"
genre: "rag"
url: "https://exbridge.jp/vibeblog/2026-12-16-shanai-bunsho-ai-kensaku-fess-bge-m3.html"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "精度・処理時間の数値は著者による、架空の見積40件と技術記事45本・24問を使った実験の報告であり、独立実測ではない。別のデータや環境での再現性・実用性能は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/xb_bittensor/status/2133135658915131684"]
fetched_at: "2026-12-26T07:03:38.937847+00:00"
---

# 過去の見積と技術資料を AI に聞ける社内検索｜全文検索 Fess と bge-m3 を混ぜて、言い換えにも型番にも当てる

## テーマ

- 社内文書検索で、全文検索 Fess と意味検索 bge-m3 の結果を Reciprocal Rank Fusion（RRF）で統合する構成。

## 著者の主張

- 著者は、架空の見積40件と技術記事45本、計24問を使った試行で、Fess単体は正解資料が上位5件に14〜15問、bge-m3単体は23問、RRF統合は24問だったと報告している。著者は、言い換えに意味検索、型番などの一致に全文検索が役立ち、順位統合で双方の結果を使えると説明している。これらの性能値と効果は著者の報告である。

## 裏取り・注意点

- 記事には、Fessとbge-m3の順位をRRFで混ぜるPythonコード、Fess用の複数検索語の生成、文書を約400字・80字重複で分割する設定、検索結果からAIへ渡す箇所を組み立てる説明がある。Fess公式READMEはJavaランタイムで動作し、PDF等の文書形式を扱うことを記載。BAAI公式モデルカードはbge-m3が100超の言語に対応すると説明している。記事の構成・測定値を独立再現したものではない。

対応言語: BAAI公式モデルカードによると、bge-m3は100超の言語に対応。記事で使ったOllama上のモデル構成について、記事は日本語を含む多言語と述べている。（出典: https://huggingface.co/BAAI/bge-m3）
日本語対応: bge-m3は100超の言語に対応すると公式モデルカードに記載。記事も日本語を含む多言語対応と説明している。（出典: https://huggingface.co/BAAI/bge-m3）

## 出典

- 記事本文（2026-12-16公開）: https://exbridge.jp/vibeblog/2026-12-16-shanai-bunsho-ai-kensaku-fess-bge-m3.html
Fess公式README: https://github.com/codelibs/fess/blob/main/README.md
BAAI bge-m3公式モデルカード: https://huggingface.co/BAAI/bge-m3

## 変更履歴

- 2026-12-26: 初回登録
