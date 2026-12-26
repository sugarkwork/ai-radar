---
name: "Kromacut"
genre: "other"
url: "https://github.com/vycdev/Kromacut"
repo: "vycdev/Kromacut"
license: "AGPL-3.0"
stars: 376
language: "TypeScript"
created: "2025-09-11"
updated: "2026-12-24"
forks: 44
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 307290
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/menrva33/status/2133129338614616170"]
fetched_at: "2026-12-26T07:20:02.580333+00:00"
---

# Kromacut

## 出来ること

- READMEによると、画像の編集、色数削減、ノズル幅に対する細部の確認、フィラメント層の自動計画と手動設定、3Dプレビュー、STL／3MF出力に対応する。画像から多色の積層造形モデルを準備し、フィラメント交換の指示を含む出力を作成できる。

## 目的・背景

- 画像を多色の3Dプリントに使えるよう準備し、フィラメント層を計画してSTLまたは3MFに出力するためのアプリとしてREADMEに紹介されている。ブラウザー版とデスクトップ版が案内されている。

## 依存関係

- 開発・実行手順としてNode.js 22.18以上とnpmを記載。開発スタックはReact、TypeScript、Vite、Three.js。デスクトップビルドはTauriを使用し、ビルドにはRustとwasm32-unknown-unknownターゲットが必要とREADMEに記載されている。

## 実行条件

- READMEの開発手順は `npm ci` の後に `npm run dev`。デスクトップ配布物はWindows、macOS（Apple Silicon／Intel）、Linux向けが案内されている。ブラウザー版の利用環境要件の詳細は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発する場合はNode.js 22.18以上とnpmを用意し、リポジトリで `npm ci`、続けて `npm run dev` を実行する。CLIの例では `npm run cli -- inspect photo.jpg --json` で画像を調べ、`npm run cli -- export ... -o print.3mf` で3MFを出力する。

## 変更履歴

- 2026-12-26: 初回登録
