---
name: "OpenVector"
genre: "image-gen"
url: "https://github.com/Microck/openvector"
repo: "Microck/openvector"
license: "AGPL-3.0"
stars: 809
language: "Rust"
created: "2026-10-29"
updated: "2026-12-31"
forks: 38
open_issues: 2
commits_30d: 76
commit_cadence: "daily"
commits_90d: 100
size_kb: 98768
archived: false
flags: ["unverified"]
risk_notes: "README自身が、入力すべてに対する正確な互換性・網羅性は保証しないと記載しています。LinuxのWayland対応は未検証です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126337754380251220"]
fetched_at: "2027-01-01T19:11:07.037612+00:00"
---

# OpenVector

## 出来ること

- PNG、JPEG、BMP、GIF、TIFFを編集可能なベクター画像に変換します。自動トレース、パレット調整、セグメント編集、背景除去、バッチ変換に対応し、SVG、PDF、EPS、AI、DXF、EMFおよびラスター形式で書き出せます。READMEはWebエディターで画像がブラウザー内に留まりアップロードされないと説明しています。

## 目的・背景

- ブラウザー、デスクトップ、CLI、Node.jsから利用できるラスター画像からベクター画像への変換ツールです。READMEによると各提供形態は同じRustエンジンを使用します。

## 依存関係

- ソースからビルドする場合、Node.js 22.19以降、npm、rust-docsコンポーネント付きRust、Git、Cコンパイラー／リンカーが必要です。CLIのnpmパッケージは追加のネイティブバイナリをダウンロードせず、Rustも不要とREADMEに記載されています。

## 実行条件

- WebエディターはWebGL2とshared WebAssembly memory対応ブラウザーが必要です。デスクトップ版はmacOS Apple Silicon／Intel、Linux amd64／arm64、Windows 10/11 x64向けパッケージがREADMEに記載されています。LinuxパッケージはUbuntu 24.04とglibc 2.39を対象とし、X11でテスト済み、Waylandは未検証です。CLIとNode.jsライブラリはNode.js 22.19以降を必要とし、Windows ARM64ではx64版Node.jsが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー版は https://openvector.app/editor/ を開きます。CLIは `npm install openvector` の後、`npx openvector vectorize logo.png --output logo.svg` を実行します。

## 変更履歴

- 2027-01-01: 初回登録
