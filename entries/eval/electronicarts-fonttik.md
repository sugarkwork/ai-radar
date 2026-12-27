---
name: "Fonttik"
genre: "eval"
url: "https://github.com/electronicarts/fonttik"
repo: "electronicarts/fonttik"
license: "BSD-3-Clause"
stars: 70
language: "C++"
created: "2022-07-04"
updated: "2025-12-03"
forks: 9
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 294228
archived: false
flags: ["unverified"]
risk_notes: "公式READMEに記載された機能説明で、独立した実機検証は未実施。法令・規制等への適合を保証または認証するツールではないとREADMEに明記されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2137011743260053815"]
fetched_at: "2026-12-27T11:12:14.226444+00:00"
---

# Fonttik

## 出来ること

- 画像・動画内の文字を検出し、設定した基準に照らして文字サイズと背景との輝度コントラストを検査する。結果はコンソールとログに出力でき、検出した文字領域を合否色で重ねたサイズ用・コントラスト用の画像も出力できる。画像分析では色覚特性のシミュレーションフィルターも利用できる。

## 目的・背景

- 画面解像度またはDPIに対する文字サイズと、背景に対する輝度コントラストを確認し、文字を読みやすくするための分析ツール。法令・規制等への適合を保証、認証、検証するものではないとREADMEに記載されている。

## 依存関係

- 依存関係はREADMEが案内するvcpkg.jsonに記載。vcpkgを使ってCMakeから依存関係を取得・ビルドする場合は、VCPKG_ROOT環境変数またはCMakePresets.jsonの設定が必要。READMEにはOpenCVの検出バックエンドとしてEASTとDBが記載されている。

## 実行条件

- README記載の対応プラットフォームはLinux、Windows、macOS。CMakeプロジェクトとしてC++環境でビルドする。実行時は解析する画像ファイルまたはフォルダーのパスを指定し、必要に応じて-cで設定ファイル、-aで非同期保存を指定する。CUDA利用にはNVIDIA GPUとコンパイラーが必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. vcpkgとCMakeを用意し、必要ならVCPKG_ROOTを設定する。2. READMEの例に従い、`cmake --preset windows-release`、続けて`cmake --build --preset windows-release`でビルドする。3. FonttikAppに解析対象のファイルまたはフォルダーを渡して実行する。設定は既定のconfig.jsonを使うか、`-c`で別ファイルを指定する。

## 変更履歴

- 2026-12-27: 初回登録
