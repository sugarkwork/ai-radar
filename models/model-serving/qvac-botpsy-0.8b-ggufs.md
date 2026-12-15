---
name: "BotPsy-0.8B-GGUFs"
genre: "model-serving"
url: "https://huggingface.co/qvac/BotPsy-0.8B-GGUFs"
model: "qvac/BotPsy-0.8B-GGUFs"
license: "apache-2.0"
downloads: 7495
likes: 27
created: "2026-11-10"
updated: "2026-11-11"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2121501642046546368"]
fetched_at: "2026-12-15T06:59:29Z"
---

# BotPsy-0.8B-GGUFs

## 出来ること

- BotPsy-0.8BをGGUF形式で利用できる。配布者は関数呼び出しや複数段階のエージェント作業向けとして説明し、カレンダー、メール、メッセージ、検索などのツール連携例を挙げている。モデルがツールを実行するには、アプリ側でツールを定義して呼び出しを処理する必要がある。

## 目的・背景

- QVAC/Tether AI Researchによる、Qwen3.5-0.8Bを基にツール呼び出し向けに調整した0.8Bパラメータのモデル。配布者は、端末上で動かす用途と低〜中難度のエージェント作業を想定用途としている。ベンチマークの成績は配布者による評価報告であり、独立した実用評価ではない。

## 収録ファイル

- 公式リポジトリには `botpsy-0.8b-bf16.gguf`（約1.52 GB）、`botpsy-0.8b-q8_0.gguf`（約0.81 GB）、`botpsy-0.8b-q4_k_m-imat.gguf`（約0.53 GB）が記載されている。BF16は非量子化、Q8_0はimatrixなし、Q4_K_Mはimatrix校正済み。

## 実行条件

- 配布者の例ではllama.cppで実行し、ツール呼び出しにはチャットテンプレートとthinkingを有効にする。サーバー例はコンテキスト長32768、温度0.3、top-p 0.95、top-k 20、presence penalty 1.5。必要な実行環境や性能はハードウェアとllama.cppのビルド等に依存する。

対応言語: 英語を推奨。QVACの製品説明では、中国語、フランス語、イタリア語、ポルトガル語、スペイン語、ロシア語、ヒンディー語で指示追従もテストしたと記載。（出典: https://qvac.tether.io/models/botpsy）
日本語対応: 日本語対応は確認できず不明。掲載されている言語説明は英語を推奨し、列挙された言語でテストしたというもの。（出典: https://qvac.tether.io/models/botpsy）

## 使い方

- 配布者記載のllama.cpp例：`hf download qvac/BotPsy-0.8B-GGUFs botpsy-0.8b-q8_0.gguf --local-dir .` でQ8_0ファイルを取得し、`llama-server -m botpsy-0.8b-q8_0.gguf --jinja -c 32768 --temp 0.3 --top-p 0.95 --top-k 20 --presence-penalty 1.5 --chat-template-kwargs '{"enable_thinking": true}' --port 8080` でサーバーを起動する。続いてOpenAI互換の `/v1/chat/completions` に、messagesとfunction形式のtoolsを含めてリクエストする例がある。記載手順の動作はここでは独立検証していない。

## 変更履歴

- 2026-12-15: 初回登録
