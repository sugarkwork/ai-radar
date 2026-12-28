---
name: "Dora"
genre: "other"
url: "https://github.com/dora-rs/dora"
repo: "dora-rs/dora"
license: "Apache-2.0"
stars: 4153
language: "Rust"
created: "2022-02-17"
updated: "2026-12-28"
forks: 555
open_issues: 337
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36667
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137475421742764490"]
fetched_at: "2026-12-28T23:41:40.969397+00:00"
---

# Dora

## 出来ること

- YAMLで型付きの入出力を持つデータフローを定義し、Rust・Python・C・C++でノードを実装して同じデータフロー内で組み合わせられる。Pythonオペレーターのホットリロード、ROS 2のトピック・サービス・アクション連携、記録・再生、監視機能もREADMEに記載されている。

## 目的・背景

- リアルタイムのロボティクスおよびAIアプリケーションを構築するためのデータフロー指向フレームワーク。READMEは共有メモリIPCやZenohを使うデータプレーンなどを特徴として挙げている。性能数値はREADMEのプロジェクト側の説明であり、ここでは独立測定として扱わない。

## 依存関係

- READMEのPythonクイックスタートでは、`dora-rs`、`numpy`、`pyarrow`のインストールを案内。ソースからPython APIを開発する場合はmaturin 1.8以上が必要と記載されている。

## 実行条件

- README記載の導入手段は、crates.ioからのCLI導入、PyPIからのPython API導入、ソースビルド、macOS/LinuxおよびWindows向けインストーラー。Pythonノードの実行にはPython operator support機能が必要で、ビルド機能表では既定で無効とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPythonクイックスタートに従い、`cargo install dora-cli`、`pip install dora-rs numpy pyarrow`を実行し、公式リポジトリを取得して`dora run examples/python-dataflow/dataflow.yml`を実行する。READMEはPyPIパッケージ名が`dora-rs`であることも明記している。

## 変更履歴

- 2026-12-28: 初回登録
