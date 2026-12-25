---
name: "LLM-jp-4.2 モデルの公開"
genre: "article"
url: "https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/"
published: "2026-12-25"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/alfredplpl/status/2136320497965240393"]
fetched_at: "2026-12-25T08:01:48.099041+00:00"
---

# LLM-jp-4.2 モデルの公開

## テーマ

- LLM-jp-4.2 8Bの事後学習、評価方法、公開成果物を解説する国立情報学研究所の技術記事。GGUF・FP8量子化版、EAGLE-3ドラフトモデル、SFT・DPO・RLデータへのリンクも掲載。

## 著者の主張

- 著者らはSFTとDPOの後、数学・競技プログラミング・ソフトウェア修正の3分野で強化学習を行い、Task ArithmeticとMulti-Teacher On-Policy Distillationで統合したと説明する。ツール呼び出し中の推論履歴を保持するChat Templateの変更や、タスク環境のテストによる検証手順も紹介。性能向上は著者らの評価結果に基づく。

## 裏取り・注意点

- 公式記事で学習工程、評価設定、配布リンクを確認。一般タスクでは温度0.8、top-p 1.0、top-k 64、seed 0を指定し、reasoning effortは主にhigh。エージェント評価では4試行の平均を報告する。Mac上のLM Studioでの動作やテトリス生成は元投稿者の報告で、記事による実証は確認できない。実用性・再現性は独立に未確認（unverified）。

対応言語: LLM-jp-4.2の日本語・英語の質問応答と双方向翻訳が評価対象。WMT20 EN→JA / JA→ENを使用。（出典: https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/）
日本語対応: LLM-jp-4.2は日本語を重視して開発され、日本語タスクおよび英日翻訳の評価が掲載されている。（出典: https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/）

## 出典

- 国立情報学研究所 大規模言語モデル研究開発センター「LLM-jp-4.2 モデルの公開」児玉貴志、Yunang Wu、清丸寛一、目時大暉、2026-12-25。https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/

## 変更履歴

- 2026-12-25: 初回登録
