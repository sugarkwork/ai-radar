---
name: "Bleed"
genre: "other"
url: "https://github.com/anomalyco/bleed"
repo: "anomalyco/bleed"
license: "MIT"
stars: 475
language: "unknown"
created: "2026-12-29"
updated: "2026-12-31"
forks: 35
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15671
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/aiaicreate/status/2138082340496896042"]
fetched_at: "2026-12-31T08:49:26.835650+00:00"
---

# Bleed

## 出来ること

- ブラウザー上のキャンバスでレイアウト、写真編集、GPUシェーダー、コードを扱うデザインツール。MCPクライアントを接続し、開いているファイルをエージェントと共同編集できる。READMEによると、`.bleed`、`.fig`、`.psd`、`.svg`、HTML、画像を開き、`.bleed`、レイヤー付きPSD、SVG、PDF、PNG、JPG、WebPを書き出せる。

## 目的・背景

- デザイン、写真編集、シェーダー、コードを一つのキャンバスで扱い、人とエージェントが同じファイルで作業できるデザインツールとして説明されている。

## 依存関係

- ソースビルド手順ではBlood v0.0.25と、macOS向けにHomebrew経由で`llvm@22`、`lld@22`、`binaryen`を導入する手順が示されている。LinuxではDockerを使うよう記載。

## 実行条件

- ブラウザー版のほか、README記載のデスクトップα版はmacOS（Apple silicon）、Windows（x64）、Linux（x64）向け。オフライン利用は初回アクセス後にエディター等が端末へキャッシュされると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー版はREADMEの「Open the editor」から開く。MCPクライアントには`https://bleed.build/mcp`を登録し、エディターで「Agents → Connect agent」を選んで接続コードを渡す。CLIを使う場合はソースからビルド後、`bleed new poster.bleed --sample showcase`でサンプルファイルを作成できる。

## 変更履歴

- 2026-12-31: 初回登録
