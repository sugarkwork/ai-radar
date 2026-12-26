---
name: "Gearboy"
genre: "mcp-server"
url: "https://github.com/drhelius/Gearboy"
repo: "drhelius/Gearboy"
stars: 1252
forks: 175
open_issues: 3
size_kb: 87806
language: "C++"
created: "2012-07-19"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 59
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124397468351713583"]
fetched_at: "2026-12-26T21:18:43.070119+00:00"
---

# Gearboy

## 出来ること

- Game Boy、Game Boy Color、Super Game Boyのエミュレーター。セーブステートのプレビューと巻き戻し、入力遅延を減らすrun-ahead、デスクトップ版とlibretro coreでの2インスタンス間リンクケーブルに対応。デバッガーには逆アセンブラ、ブレークポイント、メモリエディター、VRAMビューアーなどがあり、MCPサーバーは実行制御やメモリ確認などをAI支援デバッグ向けに公開する。

## 目的・背景

- C++で実装されたクロスプラットフォームのGame Boy系エミュレーター。READMEはMCPサーバーをAI支援デバッグ・開発向けとして説明している。

## 依存関係

- READMEではLinuxでlibsdl3が必要になる場合があると記載。WindowsではVisual C++ RedistributableとOpenGL Compatibility Packが必要になる場合がある。

## 実行条件

- 単体版の対応OSはWindows、Linux、BSD、macOS。libretro版は別途多数の対応プラットフォームが記載されている。配布ページにはWindows x64/ARM64、macOS Apple Silicon/Intel、Ubuntu 24.04/26.04 x64/ARM64向けの配布物が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownloadsから利用環境に合う配布物を選ぶ。ROMをGUIへドラッグ＆ドロップするか、コマンドラインで `gearboy [rom_file]` として起動できる。MCPサーバーの設定手順は添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-26: 初回登録
