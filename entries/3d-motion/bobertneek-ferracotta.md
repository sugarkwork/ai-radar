---
name: "Ferracotta"
genre: "3d-motion"
url: "https://github.com/BobertNeek/Ferracotta"
repo: "BobertNeek/Ferracotta"
license: "Apache-2.0"
stars: 13
forks: 3
open_issues: 0
size_kb: 75570
language: "Rust"
created: "2026-12-17"
updated: "2026-12-23"
archived: false
commits_30d: 83
commits_90d: 83
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2135707008280252579"]
fetched_at: "2026-12-23T20:18:34.886479+00:00"
---

# Ferracotta

## 出来ること

- Rust製の3Dクリーチャー作成ツールとBevyプラグイン。クリーチャーを編集し、WalkとGreetのクリップを含むリグ付きglTF/GLBを出力できる。Bevy 0.20.1のゲームに、キャラクター作成機能またはランタイム描画機能として組み込める。

## 目的・背景

- Spore風の背骨とパーツを使うクリーチャー作成ワークフローを、RustとBevyのオープンソースツールセットとして提供するとREADMEは説明している。

## 依存関係

- StudioとCLIのCargoインストール手順ではRust 1.100.1とBevyのシステム依存関係が必要。Bevyプラグイン0.2.0はBevy 0.20.1向け。

## 実行条件

- デスクトップ配布物はWindows、macOS、Linux向けに案内されている。Cargoでインストールする場合は `cargo install --locked --version '=0.2.0' ferracotta` を実行し、`ferracotta-studio` で起動する。Bevyゲームへの追加例は `cargo add bevy_ferracotta@0.2.0 --features editor`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 単体利用ではREADME記載のCargoコマンドでインストールして `ferracotta-studio` を起動する。Bevyゲームへ組み込む場合はプラグインを追加し、`StudioTemplate::unbranded().install(app)?` でテンプレートをインストールしてからセッションを開く。

## 変更履歴

- 2026-12-23: 初回登録
