---
name: "Darkline"
genre: "other"
url: "https://github.com/anomalyco/darkline"
repo: "anomalyco/darkline"
license: "Apache-2.0"
stars: 1327
forks: 65
open_issues: 55
size_kb: 113160
language: "Rust"
created: "2026-12-02"
updated: "2026-12-21"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134500295430242772"]
fetched_at: "2026-12-21T09:59:51.167070+00:00"
---

# Darkline

## 出来ること

- READMEによると、PDFの表示、タブ、テキスト選択・検索、スキャンや画像のOCR、ページ編集、注釈、フォーム、署名に対応。CLIではPDF情報のJSON出力や署名検証ができる。AI機能はないと明記されている。

## 目的・背景

- Rune上に構築されたRust製のネイティブPDFリーダー。作者はGUIの操作をCLIからも利用でき、スクリプトやエージェントに組み込めると説明している。実用性・再現性は未確認。

## 依存関係

- Rustはrust-toolchain.tomlで指定。rustupのcargoを使用する。Linuxのリンクにはlibxkbcommon-devが必要。X11では実行時にlibxkbcommon-x11-0が必要。Nix flakesも利用可能。

## 実行条件

- READMEにLinuxとX11の依存条件を記載。その他のOSの対応状況は不明。署名には証明書ファイルが必要。署名検証はローカルのシステムルートを使うと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `cargo build --release` を実行。GUIは `target/release/reader-desktop file.pdf`、情報取得は `target/release/darkline info file.pdf --json`。コマンド一覧は `darkline --help`。Nixでは `nix build .#cli` でCLIのみビルドできる。

## 変更履歴

- 2026-12-22: 初回登録
