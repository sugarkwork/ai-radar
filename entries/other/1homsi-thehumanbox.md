---
name: "The Human Box"
genre: "other"
url: "https://github.com/1homsi/thehumanbox"
repo: "1homsi/thehumanbox"
license: "MIT"
language: "Rust"
created: "2026-05-07"
updated: "2026-12-31"
forks: 25
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 72848
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・動作説明を確認した。独立した実機検証は行っていない。デスクトップ版は未署名であり、READMEはWindowsのSmartScreen警告への対応とLinuxでの実行権限設定を案内している。"
stars: 225
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126345302634586252"]
fetched_at: "2027-01-01T20:36:39.926065+00:00"
---

# The Human Box

## 出来ること

- ブラウザーで動作する文明シミュレーション。45時代にわたり人々が学習し、部族を形成し、言語・都市・宗教を発展させ、戦争や条約を経験する。地形変更、祝福・疫病・災害などの介入ができる。人物の物語、記憶、関係、信念、家系図を閲覧でき、世界はローカルに保存・エクスポートできる。

## 目的・背景

- READMEは、シミュレーション全体がRustからWebAssemblyにコンパイルされて端末上で動き、ホストされたシミュレーションAPIへ接続せず、シミュレーション内で思考・会話・年代記を生成すると説明している。

## 依存関係

- READMEの開発用クライアント手順では、Rust stable、wasm-pack、Node 24、pnpmが必要。通常のブラウザー利用に必要な追加依存条件はREADMEに記載されていない。

## 実行条件

- ブラウザー版はインストール不要で、端末上で動作するとREADMEに記載。デスクトップ版はWindows・Linux向けインストーラーをReleasesから取得する案内がある。macOS向けには最新リリースを取得するインストールスクリプトを掲載。デスクトップアプリは未署名と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Play in your browser」からブラウザー版を開いて遊ぶ。開発クライアントを起動する場合はRust stable、wasm-pack、Node 24、pnpmを用意し、`make install`、`make wasm`、`make client`を実行する。

## 変更履歴

- 2027-01-01: 初回登録
