---
name: "GPUI"
genre: "other"
url: "https://github.com/zed-industries/gpui"
repo: "zed-industries/gpui"
license: "unknown"
stars: 8939
language: "Rust"
created: "2022-06-20"
updated: "2026-12-26"
forks: 597
open_issues: 539
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36516
archived: false
flags: ["unverified"]
risk_notes: "pre-1.0でAPI変更があり得ます。READMEは最低対応Rust版を保証せず、最新stableを追跡すると記載しています。Webの既定のマルチスレッドビルドにはnightly Rustが必要です。READMEの設計目標・効果説明は独立した実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2132276886885834953"]
fetched_at: "2026-12-26T20:54:09.326320+00:00"
---

# GPUI

## 出来ること

- RustでGPU加速のUIを構築できます。READMEによるとmacOS、Windows、Linux、FreeBSDでネイティブ動作し、WebAssembly経由でブラウザーでも動作します。iOS対応は実験段階です。Flexboxレイアウト、Rustのメソッド呼び出しによるスタイル指定、状態変更後に`cx.notify()`を呼んで次フレームを描画する仕組みを備えます。

## 目的・背景

- ZedとDeltaの開発元が作るRust向けUIフレームワークです。READMEは各プラットフォームのグラフィックスAPIを直接使う設計や、120fpsで描画する設計目標を説明しています。またZedとDeltaで使われていると記載しています。これらはREADME上の説明であり、独立した性能測定結果ではありません。

## 依存関係

- デスクトップアプリでは`gpui`がUI型を提供し、`gpui_platform`がOSとの接続を担います。READMEは両crateを一緒に更新するよう案内しています。OSごとのシステム依存関係は公式インストール資料を参照するよう記載されています。

## 実行条件

- READMEは最低対応Rust版を保証せず、最新stableを追跡するとしています。Webの既定マルチスレッドビルドにはnightly Rustが必要です。デスクトップ実行にはOS向けのシステム依存関係をインストールします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順：`cargo new my-app`、`cd my-app`、`cargo add gpui gpui_platform --features gpui_platform/font-kit,gpui_platform/wayland,gpui_platform/x11`を実行します。次に`src/main.rs`を公式quick start例に置き換え、`cargo run`で起動します。

## 変更履歴

- 2026-12-26: 初回登録
