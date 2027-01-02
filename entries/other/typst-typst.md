---
name: "Typst"
genre: "other"
url: "https://github.com/typst/typst"
repo: "typst/typst"
license: "Apache-2.0"
stars: 58222
language: "Rust"
created: "2019-09-24"
updated: "2027-01-01"
forks: 1875
open_issues: 1387
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 143838
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xclayo/status/2126314354060431783"]
fetched_at: "2027-01-02T03:52:46.949824+00:00"
---

# Typst

## 出来ること

- Typstのマークアップで文書を組版し、CLIからPDFへコンパイルできる。数式、参考文献管理、スクリプト機能を備える。

## 目的・背景

- LaTeX相当の表現力を目指し、より学びやすく使いやすい組版システムとして設計されていると公式READMEが説明している。コンパイラとCLIを含むリポジトリ。

## 依存関係

- CLIの利用に必要な追加依存関係はREADMEに明記されていない。ソースからビルドする場合は最新安定版Rustが必要。

## 実行条件

- Linux、macOS、Windows向けの導入方法がREADMEに記載されている。配布バイナリを入手する方法のほか、macOSはHomebrew、Windowsはwinget、Rust環境ではCargoを利用できる。Dockerイメージも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Typstをインストールして、`typst compile file.typ` を実行すると作業ディレクトリにPDFを作成できる。変更を監視して再コンパイルするには `typst watch file.typ` を使う。

## 変更履歴

- 2027-01-02: 初回登録
