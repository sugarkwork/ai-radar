---
name: "PrusaSlicer"
genre: "mcp-server"
url: "https://github.com/prusa3d/PrusaSlicer"
repo: "prusa3d/PrusaSlicer"
license: "AGPL-3.0"
stars: 9596
language: "C++"
created: "2016-03-01"
updated: "2026-12-16"
forks: 2430
open_issues: 988
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 485884
archived: false
flags: ["unverified"]
risk_notes: "添付の公式READMEでは、投稿にあるMCPサーバー機能、localhost限定、プロジェクト読込・スライス・G-code出力・プレビュー取得の手順を確認できない。これらの主張は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135493890958598190"]
fetched_at: "2026-12-23T03:11:25.535182+00:00"
---

# PrusaSlicer

## 出来ること

- 公式READMEによると、3Dモデルから3Dプリント用の指示を生成し、FDMおよびmSLAプリンターに対応する。印刷設定、オブジェクトの編集、複数プロジェクトや複数ベッドの管理、生成された指示の3Dプレビュー、GUIなしでのCLI自動化機能が記載されている。投稿にあるMCP連携機能は添付READMEでは確認できない。

## 目的・背景

- 3Dモデルをプリンター用の指示に変換するスライサー。Prusa製プリンター以外に、幅広いメーカーの機器をサポートするとREADMEに記載されている。

## 依存関係

- READMEではスライス処理にClipper、基本型と線形代数計算にEigen、GUIにwxWidgetsを使用すると説明している。完全なライブラリ一覧はソースツリーのdeps/およびbundled_deps/にあるとしている。

## 実行条件

- README記載の技術スタックはC++、CMakeで、コンパイラーはC++20対応が前提。Windows・macOS向けはGitHub Releasesから入手でき、Linux向けはFlathubから配布されると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順はPrusaSlicerプロジェクトページからソフトウェアをダウンロードして、掲載された手順に従ってインストールすること。ソースからビルドする場合はREADMEが案内するdoc/Build.mdを参照する。投稿にあるMCPサーバーの有効化手順は確認できない。

## 変更履歴

- 2026-12-23: 初回登録
