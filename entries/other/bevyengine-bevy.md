---
name: "Bevy"
genre: "other"
url: "https://github.com/bevyengine/bevy"
flags: ["unverified"]
risk_notes: "READMEによると開発初期段階で、未実装の重要機能や疎なドキュメントがあり、APIの破壊的変更も定期的に発生する。移行が容易とは限らない。"
repo: "bevyengine/bevy"
stars: 50644
forks: 5218
open_issues: 3662
size_kb: 185062
language: "Rust"
created: "2020-01-18"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/RealMarvelX/status/2134639455474442400"]
fetched_at: "2026-12-20T21:56:57.429853+00:00"
---

# Bevy

## 出来ること

- 2D・3Dゲーム開発を目的とするRust製エンジン。ECSを用いたデータ指向設計で、必要な構成要素を選択できる。コードは原則MITまたはApache-2.0の選択制。外部由来のコードやアセットには別条件があり得る。

## 目的・背景

- 独自のゲーム世界を構築するためのモジュール式エンジン。READMEは並列化可能なアプリケーションロジックと短いコンパイル時間を設計目標として掲げている。

## 依存関係

- RustとCargoを使用する。OS別の開発環境構成は公式Setupガイドを参照。READMEでは最新安定版に近いRustが最低対応版となる傾向を説明している。

## 実行条件

- 公式Setupガイドに従って環境を構成する。標準設定ではstable Rustでビルド可能とREADMEに記載。main開発ブランチから最新リリースへ切り替えてサンプルを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをクローンし、Setupガイドの準備後、リポジトリ内で `git checkout latest`、続いて `cargo run --example breakout` を実行する。

## 変更履歴

- 2026-12-20: 初回登録
