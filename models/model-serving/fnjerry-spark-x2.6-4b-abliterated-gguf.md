---
name: "Spark-X2.6-4B-abliterated-GGUF"
genre: "model-serving"
url: "https://huggingface.co/fnjerry/Spark-X2.6-4B-abliterated-GGUF"
model: "fnjerry/Spark-X2.6-4B-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Q4_K_Mの重みファイルは2.60 GBだが、実行に必要なメモリ量はコンテキスト長や環境に依存する。配布者は1Mトークンのコンテキスト対応を記載する一方、1Mトークン時はサーバー向けの負荷と説明しているため、2.6 GBのノートPCで動作するとは確認できない。拒否率の数値は配布者の報告で、独立検証ではない。"
downloads: 2520
likes: 4
created: "2026-11-16"
updated: "2026-11-16"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SparkLLM/status/2124558415896965284"]
fetched_at: "2026-12-27T03:51:52.841004+00:00"
---

# Spark-X2.6-4B-abliterated-GGUF

## 出来ること

- Spark-X2.6-4BをHeretic v2とArbitrary-Rank Ablationで加工したモデルのGGUF量子化ファイルを配布。配布者は、thinkingの制御とtool-call形式を維持したと説明している。

## 目的・背景

- 配布者はローカルエージェント、コーディング、セキュリティ研究向けとして紹介している。拒否応答を抑える加工を意図したモデルであり、元モデルが拒否する依頼にも応答する場合があると配布者自身が注意している。

## 収録ファイル

- BF16および各種量子化のGGUFを配布。Q4_K_Mは2.60 GBで配布ページ上の推奨既定版、Q6_Kは3.38 GBで品質重視向けと記載。

## 実行条件

- GGUFのspark2_5アーキテクチャに対応したllama.cppが必要。配布ページではbuild 11669での確認を記載し、対応前の古いビルドでは読み込めないとしている。長いコンテキストでは追加メモリが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例: `llama-server -hf fnjerry/Spark-X2.6-4B-abliterated-GGUF:Q4_K_M --jinja -ngl 99 -fa on -c 32768`。thinking制御やtool callのチャットテンプレート処理には`--jinja`を付けるよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録
