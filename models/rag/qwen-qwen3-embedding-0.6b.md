---
name: "Qwen3-Embedding-0.6B"
genre: "rag"
url: "https://huggingface.co/Qwen/Qwen3-Embedding-0.6B"
model: "Qwen/Qwen3-Embedding-0.6B"
license: "apache-2.0"
downloads: 4360034
likes: 1332
created: "2025-06-03"
updated: "2026-04-20"
flags: ["unverified"]
risk_notes: "投稿に示された「16GBメモリのMac／8GB VRAMのPC」などの推奨構成で、このモデルが実用的に動作するかは一次資料から確認できない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:38:22.410053+00:00"
---

# Qwen3-Embedding-0.6B

## 出来ること

- テキストを埋め込み表現に変換するモデル。公式資料では、テキスト検索・コード検索・分類・クラスタリング・対訳文のマイニングなどを用途として挙げている。投稿者は企業知識ベースでの利用を提案しているが、特定の知識ベース構成での検索精度や実運用は確認していない。

## 目的・背景

- Qwen3の埋め込みモデル系列に属する0.6Bパラメータのモデル。モデルカードは100以上の言語、最大32kのコンテキスト長、最大1024次元の埋め込み（32～1024次元を指定可能）と記載している。

## 収録ファイル

- Hugging Faceの公式モデルページにモデルファイルと設定ファイルを掲載。

## 実行条件

- 公式GitHub READMEの例では、Transformersは4.51.0以上、vLLMは0.8.5以上が必要。Sentence Transformersの例はsentence-transformers 2.7.0以上を要求している。実際の必要メモリや投稿の推奨PC構成での動作は未確認。

対応言語: モデルカードの記載では100以上の言語に対応。個別の言語一覧は今回確認した資料範囲では特定できず。（出典: https://huggingface.co/Qwen/Qwen3-Embedding-0.6B）
日本語対応: 日本語を含む個別言語の対応可否は、確認した公式モデルカードの記載だけでは特定できない。100以上の言語対応という一般記載はあるが、日本語対応の明示的根拠としては扱わない。（出典: https://huggingface.co/Qwen/Qwen3-Embedding-0.6B）

## 使い方

- 公式READMEにTransformers、vLLM、Sentence Transformersを使った埋め込み生成とクエリ・文書間の類似度計算例がある。検索クエリにはタスクを説明する指示文を付ける例を掲載し、READMEは用途に応じた指示文の調整を勧めている。

## 変更履歴

- 2026-12-27: 初回登録
