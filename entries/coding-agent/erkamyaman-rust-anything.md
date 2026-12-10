---
name: "Rust Anything"
genre: "coding-agent"
url: "https://github.com/erkamyaman/rust-anything"
repo: "erkamyaman/rust-anything"
license: "MIT"
language: "Rust"
created: "2026-11-16"
updated: "2026-12-10"
forks: 1361
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 345369
archived: false
flags: ["unverified"]
risk_notes: "投稿文は別のRust向けツール群を紹介しており、Rust Anythingの説明とは一致しません。READMEの比較結果・性能値は作者が掲載した報告で、独立検証はしていません。"
stars: 15927
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:46:09.526400+00:00"
---

# Rust Anything

## 出来ること

- 公式READMEによると、元プログラムの実行結果を記録し、Rust移植版を同じケースで照合します。`gate`は記録済みケースの一致に加え、fmt、clippy、`cargo test`、unsafeチェックなどを確認します。READMEは、この照合が実行したケースでの一致確認であり、プログラム全体の証明ではないと説明しています。

## 目的・背景

- Rustへ移植したプログラムが元と同じ振る舞いをするかを確かめるためのツールです。READMEには、関数単位の移植や、CLI・サーバー全体をRustのフロントドア経由で段階的に移植する使い方が記載されています。

## 依存関係

- READMEでは、インストール方法としてCargoまたはnpmを案内しています。元プログラムの実行に必要なランタイムは`rust-anything doctor`で確認する手順が示されています。具体的な依存関係は対象プロジェクトや実行環境によります。

## 実行条件

- README記載の導入例は`cargo install rust-anything`または`npm install -g rust-anything`です。導入後に`rust-anything setup`を実行し、対応するコーディングエージェントへ設定を追加できます。READMEではローカル実行、アカウント不要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：1. `cargo install rust-anything`または`npm install -g rust-anything`を実行。2. `rust-anything setup`を実行。3. `rust-anything go -- <アプリの遅いコマンド>`を実行し、`rust-anything gate`が通るまで移植を進めます。計画だけを先に見る場合は`rust-anything analyze .`を実行します。

## 変更履歴

- 2026-12-10: 初回登録
