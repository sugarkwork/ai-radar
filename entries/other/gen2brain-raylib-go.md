---
name: "raylib-go"
genre: "other"
url: "https://github.com/gen2brain/raylib-go"
repo: "gen2brain/raylib-go"
license: "Zlib"
stars: 2589
language: "C"
created: "2017-01-27"
updated: "2026-11-17"
forks: 211
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 69
size_kb: 95022
archived: false
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122147645812564220"]
fetched_at: "2026-12-20T09:26:13.708872+00:00"
---

# raylib-go

## 出来ること

- Goからraylibを利用してゲームを開発するためのバインディングです。READMEには、基本ウィンドウを開いて描画するGoコード例、追加例、Android・iOS・Wasmの例への案内があります。

## 目的・背景

- READMEでは、raylibを「ゲームプログラミングを楽しむためのシンプルで使いやすいライブラリ」と説明し、raylib向けのGoバインディングを提供するとしています。

## 依存関係

- cgo利用時の依存はOSごとに異なります。READMEはUbuntu/Fedora向けのグラフィックス関連開発パッケージ、macOS向けのXcodeまたはCommand Line Tools、Windows向けのCコンパイラ（Mingw-w64、TDM-GCCなど）を案内しています。puregoではLinux・macOS・Windowsにamd64/arm64向けraylib共有ライブラリを埋め込み、extlibタグ指定時はシステムのraylibを読み込みます。FreeBSDではシステムライブラリを読み込み、指定のgcflagsが必要です。

## 実行条件

- cgoなしではLinux、macOS、Windows、FreeBSDに対応し、`CGO_ENABLED=0`またはcgo有効時の`nocgo`ビルドタグを利用できます。puregoは32ビット非対応です。cgo利用時のプラットフォームやグラフィックスAPIはビルドタグで選べます。READMEには、最初のビルドに数分かかる場合があるとの記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール手順は `go get github.com/gen2brain/raylib-go/raylib` です。READMEのGo例では `github.com/gen2brain/raylib-go/raylib` をimportし、`InitWindow`でウィンドウを作成、描画ループで `BeginDrawing`・`ClearBackground`・`DrawText`・`EndDrawing`を呼び、終了時に `CloseWindow`を呼びます。OSごとの要件や利用するビルドタグはREADMEのRequirementsおよびBuild tagsを確認してください。

## 変更履歴

- 2026-12-20: 初回登録
