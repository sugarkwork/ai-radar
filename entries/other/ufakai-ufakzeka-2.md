---
name: "ufakzeka-2"
genre: "other"
url: "https://github.com/ufakai/ufakzeka-2"
repo: "ufakai/ufakzeka-2"
license: "Apache-2.0"
stars: 4
language: "Python"
created: "2026-12-23"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1058
archived: false
flags: ["unverified"]
risk_notes: "READMEは、公開スクリプトを実行時の記録として位置づけ、ターンキーの学習パイプラインではないと明記しています。一部の入力、隣接フォルダの補助コード、データ、重みはリポジトリに含まれません。投稿にあるTurkishMMLUの数値は、提供されたREADME本文では確認できないため掲載していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136036417268756642"]
fetched_at: "2026-12-24T20:27:44.825002+00:00"
---

# ufakzeka-2

## 出来ること

- トルコ語を主対象とする1.51Bパラメータモデルの構築に使ったコードを公開しています。READMEによると、語彙再構築、継続事前学習データの処理と学習、SFT・DPO・GRPO・量子化対応蒸留、重みブレンド、評価ハーネス、llama.cpp量子化器のPyTorch移植とGGUF検証コードを含みます。

## 目的・背景

- READMEでは、Qwen3.5-2B-Baseを基にテキスト部分を使い、65,536トークンの語彙へ再構築してトルコ語のマージを追加し、35Bトークンで継続事前学習したモデルの構築記録と説明されています。モデル重みは別のHugging Faceリポジトリで配布と記載されています。

## 依存関係

- READMEに記載された環境要件はPython 3.12以降とuvです。パイプラインの一部は、同じ作業フォルダ内の隣接フォルダにある入力や補助コードを参照します。データ、生成データ、重み、評価用データセットの一部はこのリポジトリに含まれません。

## 実行条件

- READMEのインストール・テスト例は `uv sync --extra test`、`uv run pytest` と各トレーナー等の `--selftest` です。テストとセルフテストはGPU、モデル重み、ネットワークを必要としないと記載されています。実際の学習スクリプトは単一GPUマシン群で実行した記録ですが、公開物はターンキーのパイプラインではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の確認手順は、Python 3.12以降とuvを用意し、`uv sync --extra test` を実行した後、`uv run pytest` と `uv run python -m ufakzeka2.train.sft --selftest` などのセルフテストを実行することです。実学習の再現には、READMEに記載されたリポジトリ外の入力や補助コード等が別途必要です。

## 変更履歴

- 2026-12-24: 初回登録
