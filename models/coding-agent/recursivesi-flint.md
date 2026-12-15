---
name: "Flint"
genre: "coding-agent"
url: "https://huggingface.co/RecursiveSI/flint"
model: "RecursiveSI/flint"
license: "apache-2.0"
downloads: 28375
likes: 1258
created: "2026-10-21"
updated: "2026-10-21"
flags: ["unverified"]
risk_notes: "実機での動作・再現性は未確認。評価値は開発者の報告を含み、評価条件は資料ごとに異なる。掲載された性能値は独立実測として扱わない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121424382773903720"]
fetched_at: "2026-12-15T07:01:46Z"
---

# Flint

## 出来ること

- Recursiveのモデルカードは、Flintをコードベースの調査、バグ修正、機能実装、テスト作成を想定した混合専門家言語モデルと説明している。テキスト入出力、推論、複数ターンのツール利用に対応すると記載。モデルカード掲載の評価値は開発者による報告を含む。

## 目的・背景

- モデルカードによると、Flintはコーディングエージェント向けに設計されたモデル。総パラメータ数は39.8B、トークンごとの有効パラメータ数は約2.5B。

## 収録ファイル

- 公式リポジトリにはBF16チェックポイント、モデル設定、トークナイザー、チャットテンプレート、SGLangサービングキットが含まれる。量子化版は別途配布と記載。

## 実行条件

- 公式READMEはSGLangキットで1レプリカあたりNVIDIA B300またはH200 GPUを使用する手順を案内し、ダウンロード容量を約80 GBとしている。実行にはHugging Face Hub、OpenAI Pythonクライアント、Dockerを使う例が掲載されている。Transformers用のモデリングコードは現時点で含まれないと説明。

対応言語: モデルカードは入力・出力をテキストと記載するが、対応する自然言語の範囲は明示していない。（出典: https://huggingface.co/RecursiveSI/flint）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、`pip install -U huggingface_hub openai`の後、`hf download RecursiveSI/flint --local-dir flint`でチェックポイントを取得し、`docker build -t flint-sglang sglang`でイメージを作成する。次にREADME記載のDockerコマンドでSGLangサーバーを起動し、`sglang/example_client.py`またはOpenAI互換APIクライアントから利用する。これは資料に記載された手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
