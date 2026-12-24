---
name: "Magika"
genre: "other"
url: "https://github.com/google/magika"
repo: "google/magika"
license: "Apache-2.0"
stars: 18947
language: "Rust"
created: "2023-08-22"
updated: "2026-12-15"
forks: 1200
open_issues: 174
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 239536
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135851943947804847"]
fetched_at: "2026-12-24T05:28:23.429083+00:00"
---

# Magika

## 出来ること

- ファイルの内容から形式を識別するAI利用ツール。READMEでは、Rust製CLI、Python API、JavaScript/TypeScript向けの実験的npmパッケージ、開発中のGoバインディングを案内している。CLIでは複数ファイルの同時処理や `-r` によるディレクトリの再帰スキャンができる。

## 目的・背景

- READMEによると、モデルは約1億サンプル・200以上のコンテンツ形式を使って学習・評価され、テストセットで平均約99%の精度を達成したと説明されている。READMEはこの評価値を作者側の報告として掲げており、ここでは独立測定として扱わない。

## 依存関係

- READMEでは、Magika 2.0のリリース候補について、Rustコアが外部ランタイム依存を置き換えると説明している。README記載の通常版や各言語パッケージの依存条件は、この資料からは一律に特定できない。

## 実行条件

- README記載の導入方法は、Pythonパッケージ経由のCLI、macOS/Linux向けHomebrew、Rustパッケージ、Pythonパッケージ、JavaScriptパッケージなど。2.0リリース候補ではRust CLI/crateのCUDA、macOSのMetal対応も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonパッケージを使う場合は `pip install magika`。CLIは `pipx install magika` などで導入できる。READMEの例では `magika ./tests_data/basic/python/code.py --json` でJSON出力し、`magika -r *` でディレクトリ内を再帰的に識別する。

## 変更履歴

- 2026-12-24: 初回登録
