---
name: "Train LLM From Scratch"
genre: "other"
url: "https://github.com/FareedKhan-dev/train-llm-from-scratch"
repo: "FareedKhan-dev/train-llm-from-scratch"
license: "MIT"
stars: 13926
language: "Python"
created: "2025-01-12"
updated: "2026-11-16"
forks: 1931
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 9315
archived: false
flags: ["unverified"]
risk_notes: "投稿では13MモデルをT4で約1日で学習できると述べているが、READMEの記載は無料Colab/Kaggle T4で13Mモデルを学習可能という目安で、所要時間は確認できない。性能・学習時間の独立検証は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xGky/status/2125181131188244741"]
fetched_at: "2026-12-28T01:24:00.741880+00:00"
---

# Train LLM From Scratch

## 出来ること

- PyTorchでTransformerを実装し、テキストのトークン化、事前学習、生成、SFT、報酬モデル、PPO・DPO系手法、GRPO、評価やチャットまで扱う。従来型モデルに加え、RoPE、RMSNorm、SwiGLU、GQAなどを含む現代的な構成もREADMEで紹介している。

## 目的・背景

- Transformerの仕組みと、テキストからアラインメント済みモデルまでの学習工程をコードと説明で学べるチュートリアル兼実装リポジトリ。READMEでは各工程のアルゴリズムを素のPyTorchで実装したと説明している。

## 依存関係

- README記載の基本導入は`pip install -e .`。学習用extrasはdatasetsとwandb、UI用extrasはstreamlit・pandas・altair、ドキュメント用extrasはmkdocs。Python 3.10以上のバッジがREADMEにある。

## 実行条件

- READMEによると小規模モデルはGPUなしのCPUでも実行でき、大きいモデルにはGPUが必要。無料ColabまたはKaggleのT4で13Mパラメータモデルを学習可能と記載される一方、1BモデルはT4に収まらないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ディレクトリに移動して`pip install -e .`を実行する。データ取得・ログ記録には`pip install -e ".[train]"`を追加する。READMEでは設定ファイルを編集して各学習段階を実行する構成としている。

## 変更履歴

- 2026-12-28: 初回登録
