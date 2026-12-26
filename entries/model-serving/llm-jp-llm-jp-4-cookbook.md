---
name: "LLM-jp-4 Series Cookbook"
genre: "model-serving"
url: "https://github.com/llm-jp/llm-jp-4-cookbook"
repo: "llm-jp/llm-jp-4-cookbook"
license: "Apache-2.0"
stars: 41
language: "Python"
created: "2026-03-27"
updated: "2026-12-25"
forks: 7
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 19
size_kb: 575
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるM3 Ultraでの応答について、このREADMEの提示範囲からは該当環境での動作を確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/limegreenpeper1/status/2136778361750094166"]
fetched_at: "2026-12-26T14:49:07.666855+00:00"
---

# LLM-jp-4 Series Cookbook

## 出来ること

- LLM-jp-4.0/4.1/4.2の実行例を、Transformers、vLLM、llama.cpp向けに掲載。チャットテンプレート、推論出力、Harmonyメッセージの解析に加え、vLLMでのチャットAPI提供やツール呼び出しの例を扱う。

## 目的・背景

- 各ランタイムでLLM-jp-4系列を実行するための例と設定手順をまとめたCookbook。モデルのチャット入力を扱う際のトークナイザーやHarmonyメッセージ解析上の注意点も説明している。

## 依存関係

- Python例はPython 3.13以降とuvを使用し、各ランタイムのディレクトリに依存関係マニフェストとロックファイルがある。README記載の最小安定版はTransformers 5.0.0、vLLM 0.30.0とllm-jp-vllm 0.1.1、llama.cpp v0.6.0。

## 実行条件

- 選択するランタイムとモデルに適したハードウェアおよびドライバーが必要。初回実行時は依存関係とモデルファイルを取得するネットワーク接続、または事前に用意したローカルコピーが必要。Python例はモデルリポジトリのコードを読み込むtrust_remote_code=Trueを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Transformers例はリポジトリ内で`cd llmjp4_transformers`、`uv sync --locked`、`uv run --locked example_basic.py`を実行する。vLLMのPython例は`llmjp4_vllm`に移動して同様に`uv sync --locked`と`uv run --locked example_basic.py`を実行する。llama.cppはREADME内の導入・利用ガイドに従う。

## 変更履歴

- 2026-12-26: 初回登録
