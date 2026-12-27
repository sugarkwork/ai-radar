---
name: "HyScribe"
genre: "other"
url: "https://github.com/hyscaler/HyScribe"
repo: "hyscaler/HyScribe"
license: "AGPL-3.0"
language: "Rust"
created: "2026-11-25"
updated: "2026-12-27"
forks: 33
open_issues: 46
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 157757
archived: false
flags: ["unverified"]
risk_notes: "READMEにはPHP2Shellとの関連やメモリ安全性、互換性に関する作者側の説明があるが、独立検証はこの資料から確認できない。"
stars: 1031
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131226215004737729"]
fetched_at: "2026-12-27T22:06:48.551180+00:00"
---

# HyScribe

## 出来ること

- READMEによると、HyScribeはRustで書かれたWordPress実行環境で、既存のWordPressデータベースとwp-contentを指定してサイトを提供する。PHPランタイムを使わず、プラグインとテーマはHyScribe SDK向けに移植し、WebAssemblyコンポーネントとして実行する。PHP製WordPressプラグインをそのまま実行するものではない。

## 目的・背景

- 作者は、WordPressのデータ、URL、エコシステムを維持しながらRustランタイムへ置き換える目的を説明している。READMEにはメモリ安全性やサンドボックスによるセキュリティ上の説明があるが、その効果はREADME上の作者の主張であり、ここでは独立検証していない。

## 依存関係

- READMEは、実行時にデータベース以外のランタイム依存がない静的ビルドと説明している。拡張機能のビルドにはHyScribe SDKとWebAssemblyコンポーネント対応の言語ツールチェーンが必要とされる。

## 実行条件

- READMEでは、既存のWordPressデータベースとwp-contentを用意し、hyscribeバイナリを起動してブラウザー上のセットアップウィザードを完了する流れを説明している。PHPランタイムは不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明では、hyscribeバイナリを入手し、既存のWordPressデータベースとwp-contentを指定して起動し、セットアップウィザードを完了する。詳細なインストール手順はREADMEからリンクされた公式ドキュメントに案内されている。

## 変更履歴

- 2026-12-27: 初回登録
