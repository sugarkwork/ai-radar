---
name: "DataTrove"
genre: "other"
url: "https://github.com/huggingface/datatrove"
repo: "huggingface/datatrove"
license: "Apache-2.0"
stars: 3484
language: "Python"
created: "2023-06-14"
updated: "2026-12-14"
forks: 337
open_issues: 55
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 32
size_kb: 36419
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137337737070186827"]
fetched_at: "2026-12-28T13:18:46.234743+00:00"
---

# DataTrove

## 出来ること

- 大規模なテキストデータを処理、フィルタリング、重複排除するPythonライブラリ。読み込み、抽出、フィルタ、統計、トークン処理、重複排除、書き出しなどの処理ブロックを組み合わせ、独自機能も追加できる。

## 目的・背景

- LLMの学習データなど大規模データセットのパイプライン構築を想定。READMEではローカルやSlurmクラスタで実行でき、ローカル・リモート等のファイルシステムをfsspec経由で扱えるとしている。性能や実運用上の効果は独立に確認していない。

## 依存関係

- Python 3.11以上が必要。READMEは機能別の追加依存セットとしてio、processing、s3、cli、ray、inference、decont、multilingual等を案内している。必要なセットは使う機能により異なる。

## 実行条件

- README記載の基本導入手順は `uv sync`。追加機能を使う場合は `uv sync --extra <flavour>` を指定する。実行環境としてローカル、Slurm、Ray等のexecutorが説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `CSVReader`、`SamplerFilter(rate=0.5)`、`JsonlWriter` を順に並べたpipelineを定義し、入力データを読み、ランダムに文書を選別して出力する。各ファイルは単一taskで処理されるため、READMEは並列化時に入力ファイル数とtask数の関係に注意するよう記載している。

## 変更履歴

- 2026-12-28: 初回登録
