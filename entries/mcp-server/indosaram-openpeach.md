---
name: "OpenPeach"
genre: "mcp-server"
url: "https://github.com/Indosaram/openpeach"
repo: "Indosaram/openpeach"
license: "MIT"
stars: 46
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-30"
forks: 8
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 126446
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるMCPサーバーのアクセシビリティ検査・タップ・PNG撮影の詳細は、提供されたREADME本文では確認できません。静的バンドルのビルド・共有手順は確認できます。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138107556635820180"]
fetched_at: "2026-12-30T06:48:24.206213+00:00"
---

# OpenPeach

## 出来ること

- READMEでは、React Native/Expo、SwiftUI、Capacitor、Flutterのアプリをブラウザー上でプレビューできると説明しています。`build`でHTML/JavaScript/Wasmの静的プレビューを出力し、`share --serve`で共有用に配信する手順も掲載されています。

## 目的・背景

- READMEによると、モバイルOSの仮想マシンを起動せず、フレームワークとコンポジターの境界でアプリをブラウザーに表示することを目指しています。互換性や描画差の数値はREADME内の作者による報告です。

## 依存関係

- 通常のCLI利用はBunが必要とREADMEに記載されています。別の導入方法として、Bunなしで使うmacOS/Linux向けのスタンドアロンバイナリ導入スクリプトも案内されています。

## 実行条件

- README記載の基本例は `bunx @openpeach/cli run ./your-app` です。静的プレビューは `bunx @openpeach/cli build ./your-mobile-app --out ./dist-openpeach --base-url /previews/demo/` でビルドし、`bunx @openpeach/cli share ./dist-openpeach --serve --port 4173` で配信します。Bunなしの導入スクリプトはmacOS/Linux向けとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの例に従い、`bunx @openpeach/cli run ./your-app` を実行します。2. 静的プレビューを作る場合は `bunx @openpeach/cli build ./your-mobile-app --out ./dist-openpeach --base-url /previews/demo/` を実行します。3. `bunx @openpeach/cli share ./dist-openpeach --serve --port 4173` で配信します。

## 変更履歴

- 2026-12-30: 初回登録
