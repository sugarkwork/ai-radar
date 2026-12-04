---
name: "PandasAI"
genre: "agent-framework"
url: "https://github.com/sinaptik-ai/pandas-ai"
license: "unknown"
repo: "sinaptik-ai/pandas-ai"
stars: 23969
forks: 2349
open_issues: 24
size_kb: 57432
language: "Python"
created: "2023-04-22"
updated: "2025-10-28"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Bober_smart/status/2120244596152111206"]
fetched_at: "2026-11-30T08:52:28.382401+00:00"
---

# PandasAI

## 出来ること

- READMEでは、自然言語でデータに質問し、DataFrameの内容について回答を得る機能を説明しています。複数のDataFrameを使った質問や、質問文からチャートを生成する例も掲載されています。

## 目的・背景

- 非技術者がより自然な形でデータを扱い、技術者がデータ作業の時間と労力を節約することを目的として紹介されています。

## 依存関係

- READMEの利用例では、`pandasai`に加えて`pandasai-litellm`をインストールし、LiteLLMとOpenAIのモデルを設定しています。Docker Sandboxを使う例では別途`pandasai-docker`を使用します。

## 実行条件

- README記載のPython要件は3.8以上、3.11以下です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install pandasai`と`pip install pandasai-litellm`で導入し、LiteLLMを設定してから`pai.read_csv(...)`でデータを読み込み、`df.chat("What is the average revenue by region?")`のように質問します。READMEの例はOpenAIモデルを指定しています。

## 変更履歴

- 2026-12-04: 初回登録
