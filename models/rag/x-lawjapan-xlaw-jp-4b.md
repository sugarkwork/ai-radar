---
name: "XLaw-JP-4B"
genre: "rag"
url: "https://huggingface.co/X-LawJapan/xlaw-jp-4b"
model: "X-LawJapan/xlaw-jp-4b"
license: "apache-2.0"
downloads: 42
likes: 0
created: "2026-12-24"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "司法試験の年度別スコア、Qwen3.5-4Bを基盤とすること、検索・追加学習の構成、GGUFのサイズ、Ollama／llama.cpp対応は公式モデルカード本文を取得できず確認できていない。これらは投稿者の報告として扱い、独立検証済みの性能とはみなさない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2136473288830533726"]
fetched_at: "2026-12-26T00:48:22Z"
---

# XLaw-JP-4B

## 出来ること

- 日本法に関する質問への回答を想定したモデル。公式API資料では、小型モデル `xlaw-jp-4b` による回答について、検索・出典つきで利用できると案内されている。

## 目的・背景

- 投稿者は、XLaw-JP-27Bの回答を使ってQwen3.5-4Bを追加学習したモデルと説明している。司法試験の短答式スコアや未学習年度での評価は投稿者の報告で、公式モデルカード本文では確認できていない。

## 収録ファイル

- 公式Hugging Faceモデルページで配布。GGUF版のファイル構成と個々のファイルサイズは確認できていない。

## 実行条件

- 公式API資料では `xlaw-jp-4b` をAPIモデル名として案内している。ローカル実行に必要な環境や、Ollama／llama.cpp対応は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 公式API資料では日本語の質問例が掲載され、日本法の検索と根拠つき回答を案内している。これはAPIの説明であり、モデル単体の対応言語範囲は明示されていない。（出典: https://x-law.jp/api）

## 使い方

- 公式API資料にあるAPI利用では、X-Law Agentで発行したAPIキーを使い、ベースURL `https://api.x-law.jp/v1` を設定する。ローカル利用の具体的なコマンドは確認できていない。

## 変更履歴

- 2026-12-26: 初回登録
