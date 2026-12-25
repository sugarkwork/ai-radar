---
name: "EdgeIn-Omni-2B"
genre: "agent-framework"
url: "https://github.com/EdgeInstant/EdgeIn-Omni-2B"
repo: "EdgeInstant/EdgeIn-Omni-2B"
license: "Apache-2.0"
stars: 69
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
forks: 6
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 10293
archived: false
flags: ["unverified"]
risk_notes: "READMEは性能・ベンチマーク値を作者側の報告として掲載しており、独立検証ではない。コードはApache-2.0、重みは非商用利用のCC BY-NC-SA 4.0。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2133375411409281383"]
fetched_at: "2026-12-25T09:45:12.686754+00:00"
---

# EdgeIn-Omni-2B

## 出来ること

- READMEによると、テキスト・音声・画像・動画を入力し、テキストと音声を出力するオンデバイスのマルチモーダルモデル。音声会話中も入力を処理する全二重会話と、会話中のツール呼び出しをサポートすると説明されている。Transformers、vLLM、同梱ランタイム向けのモデル構成が案内されている。

## 目的・背景

- 音声認識・言語モデル・音声合成を直列につなぐ構成の遅延や音響情報の損失、音の有無に依存するターン判定に対し、Encoder-Thinker-Talker構成でテキスト・音声・画像・動画を扱い、発話中の入力に応じて継続・停止・応答を判断する設計だとREADMEは説明する。

## 依存関係

- 音声会話サーバーのクイックスタートには Python 3.10〜3.14、NVIDIA GPU、C++コンパイラ、CUDA Toolkit が必要とREADMEに記載。`pip install ".[server]"`でサーバー依存を導入する。TransformersとvLLMは別々の利用手順が掲載されている。

## 実行条件

- 音声会話サーバーはモデルを取得して`edgeinstant-server --bundle ./EdgeIn-Omni-2B`で起動する手順。初回起動時にCUDAカーネルをコンパイルし約2分かかるとREADMEに記載。Transformersの例はCUDAへモデルと入力を移動し、vLLMの例は`edgeinstant-vllm-serve ./EdgeIn-Omni-2B --port 8000`を実行する。

対応言語: READMEの確認範囲では、入力・出力に使える自然言語の一覧は不明。（出典: https://github.com/EdgeInstant/EdgeIn-Omni-2B）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの音声会話サーバー手順: `git clone https://github.com/EdgeInstant/EdgeIn-Omni-2B.git && cd EdgeIn-Omni-2B`、`pip install ".[server]"`、`hf download EdgeInstant/EdgeIn-Omni-2B --local-dir EdgeIn-Omni-2B`、`edgeinstant-server --bundle ./EdgeIn-Omni-2B`。起動後はブラウザーで接続してマイクを有効にする。モデル自身の音声をマイクが拾わないよう、ヘッドホンの使用をREADMEが勧めている。

## 変更履歴

- 2026-12-25: 初回登録
