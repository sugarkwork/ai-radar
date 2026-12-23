---
name: "jev-curate"
genre: "eval"
url: "https://github.com/AkashPriyadarshii/jev-curate"
repo: "AkashPriyadarshii/jev-curate"
license: "MIT"
stars: 117
language: "Rust"
created: "2026-09-18"
updated: "2026-12-18"
forks: 16
open_issues: 2
commits_30d: 48
commit_cadence: "daily"
commits_90d: 94
size_kb: 1038
archived: false
flags: ["unverified"]
risk_notes: "READMEでは v0.3.0-beta.1 を実験的なベータ版と説明し、粗い部分があり得るとしています。選別品質や実運用での効果は独立に確認していません。README記載の性能・コストに関する主張は作者の説明です。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122683876573102485"]
fetched_at: "2026-12-23T02:14:15.378633+00:00"
---

# jev-curate

## 出来ること

- Rust製のCLIおよびPythonバインディングで、ParquetまたはJSONLの行をJevモデルの判定に基づいて選別するツールです。READMEには Choice、Score、Noul の判定、YAMLによるカスタムルーブリック、ストリーミング処理、再開オプション、任意のParquet出力が記載されています。これらはREADME上の機能説明で、選別品質を独立に実測した結果ではありません。

## 目的・背景

- READMEでは、合成データや事前学習データの選別を目的とするツールと説明されています。入力行を言い換えずに出力すること、ホスト側の事前チェックとJevによる判定を組み合わせることを作者が特徴として挙げています。

## 依存関係

- 通常のJev判定にはTypeSafe AIのAPIキーが必要とREADMEにあります。--dry-runはホスト側の事前フィルターのみを行い、APIキーを必要とせずAPI呼び出しも行わないと説明されています。ソースからPythonバインディングを構築する手順ではmaturinを使用します。

## 実行条件

- READMEはRustとPythonの導入方法を掲載し、Linux、macOS、Windows向けの配布方法を案内しています。Python版はPyPIのwheelを利用できるとされています。通常のAPI判定ではTypeSafe AI APIへの接続が必要です。対象環境での実行は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: Rust版は `cargo install jev-curate --version 0.3.0-beta.1`、Python版は `pip install --pre jev-curate` で導入します。次に `TYPESAFE_API_KEY` を設定し、例として `jev-curate filter train.parquet --preset reasoning-math --model jev-latest --out ./curated/ --concurrency 32` を実行します。APIを呼ばずホスト側チェックだけ行う場合は `--dry-run` を使います。

## 変更履歴

- 2026-12-23: 初回登録
