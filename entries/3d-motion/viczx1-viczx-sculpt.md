---
name: "viczx-sculpt"
genre: "3d-motion"
url: "https://github.com/viczx1/viczx-sculpt"
repo: "viczx1/viczx-sculpt"
license: "GPL-3.0"
stars: 14
language: "Rust"
created: "2026-12-14"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 35
commit_cadence: "daily"
commits_90d: 35
size_kb: 10839
archived: false
flags: ["unverified"]
risk_notes: "機能説明・手順は対象リポジトリのREADMEに基づく。作者の説明であり、実用性・再現性は未確認（unverified）。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/CY160909/status/2132997533798441155"]
fetched_at: "2026-12-17T05:16:12.202032+00:00"
---

# viczx-sculpt

## 出来ること

- READMEは、テキストやスクリプトから3Dモデルを作り、手続き型テクスチャを作成・ベイクし、リギングやキーフレームアニメーションを設定してglTF/GLB、OBJ、STL、3MF、STEP、DXFなどへエクスポートできると説明しています。MCPサーバーにはeval、inspect、tx、exportの4ツールがあるとの記載もあります。これらはREADME上の機能説明で、独立した実測ではありません。

## 目的・背景

- READMEは、AIエージェントやテキストで形状を説明したい利用者向けの軽量な3Dモデリングエンジンとして紹介しています。GPUやBlenderのインストールを必要としないとも説明しています。

## 依存関係

- READMEに記載されたビルド方法ではRustが必要です。MCPクライアントから利用する場合は、ビルドまたは入手したviczx-sculpt-mcp実行ファイルをクライアント設定で指定します。

## 実行条件

- READMEはWindows、macOS、Linux向けのリリース配布物を案内しています。ビルドする場合はRustを用いてリポジトリ内でcargo build --releaseを実行します。GPUやBlenderは不要との説明があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド手順は、git clone https://github.com/viczx1/viczx-sculpt.git、cd viczx-sculpt、cargo build --releaseです。AIエージェントから使う場合は、MCPクライアントのmcpServersにviczx-sculpt-mcpの実行ファイルパスを設定します。READMEの例ではcommandに実行ファイルのパスを指定しています。

## 変更履歴

- 2026-12-17: 初回登録
