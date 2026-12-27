---
name: "Rust3D"
genre: "3d-motion"
url: "https://github.com/eedali/Rust3D"
repo: "eedali/Rust3D"
license: "Apache-2.0"
stars: 9
language: "Rust"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 8094
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137050853118792048"]
fetched_at: "2026-12-27T13:34:00.957505+00:00"
---

# Rust3D

## 出来ること

- READMEによると、Rust製の3D・2D制作ソフトです。モデリング、スカルプト、ペイント、アニメーション、シミュレーション、レンダリング、コンポジット、動画編集に対応すると説明されています。コマンドライン、Python、MCP経由のエージェントからも操作できます。ビューと最終画像には同じパストレーサーを使うとREADMEに記載されています。

## 目的・背景

- READMEは、画面上の操作をコマンドとして扱い、メニュー、ショートカット、コマンドライン、Python、MCPから同じコマンド群を使える設計を説明しています。各コマンドは取り消し操作の単位になるとのことです。

## 依存関係

- 配布版の導入に追加依存関係が必要かはREADMEに明記されていません。ソースビルドではRust stable、Visual StudioのC++ビルドツール、Pythonが必要と記載されています。

## 実行条件

- README記載の必要環境はWindows 10または11、64 bit、AVX2対応CPU、VulkanまたはDirectX 12とbindless texturesに対応するGPUです。Python 3.9以降はアドオンとスクリプトで必要です。LinuxとmacOS向けのコード経路はあるものの、READMEでは未試用とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub ReleasesからWindows x64 ZIPを取得して展開し、`r3d.exe`を起動します。最初にオブジェクトを追加するにはShift+A、レンダリングにはF12を使います。

## 変更履歴

- 2026-12-27: 初回登録
