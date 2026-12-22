---
name: "Tear"
genre: "other"
url: "https://github.com/anomalyco/tear"
repo: "anomalyco/tear"
license: "MIT"
stars: 2181
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-21"
forks: 67
open_issues: 39
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 21836
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134298961754337510"]
fetched_at: "2026-12-21T19:13:46.387833+00:00"
---

# Tear

## 出来ること

- 実アプリに対する操作をさまざまな順序で実行し、各ステップで不変条件を確認するテストツール。並行実行や非同期タスクの順序制御、TypeScript・Rust・Swiftのプロパティベーステスト、失敗ケースの縮小、リプレイ、実行記録の閲覧をREADMEが説明している。

## 目的・背景

- 実ソフトウェアの並行性・状態・プロトコルに関するバグを、決定的テストと複数言語のプロパティベーステストで見つけるためのツールとREADMEに記載されている。

## 依存関係

- TypeScriptのモデルテストはBunを必要とする。npm版CLIのランチャーはNode.js 18以降をPATH上に必要とする。Rust利用ではtear-hostクレートを使い、Swift利用ではTearHost製品（プロパティテストではTearPBTも）を追加する。Kotlinのtear-hostはJDK 17以降とGradle 8.11以降を必要とする。

## 実行条件

- README記載の対応環境・手順はTypeScript、Rust、Swift、Kotlin、およびiOS・Androidのホスト接続。TypeScriptのプロパティテストは既存のテストランナー内で実行できる。iOS・Androidアプリはtearから直接起動できず、tearのloopback TCP待受けへ接続する方式。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TypeScriptの場合、`npm install --save-dev @anomaly/tear`（またはBun・pnpm・YarnのREADME記載コマンド）で導入し、テストから`@anomaly/tear/mbt`をimportする。`npx tear init shop`でサンプルを作り、`npx tear test shop/shop.tear.ts --plant-bug`でテストを実行する。失敗の再現には表示されたtokenを`--replay <token>`へ渡す。

## 変更履歴

- 2026-12-22: 初回登録
