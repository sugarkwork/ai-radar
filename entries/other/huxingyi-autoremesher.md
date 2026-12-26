---
name: "AutoRemesher"
genre: "other"
url: "https://github.com/huxingyi/autoremesher"
repo: "huxingyi/autoremesher"
stars: 3828
forks: 270
open_issues: 37
size_kb: 110328
language: "C++"
created: "2020-06-17"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/menrva33/status/2133129338614616170"]
fetched_at: "2026-12-26T07:17:57.160412+00:00"
---

# AutoRemesher

## 出来ること

- 高ポリゴンメッシュをクリーンなクワッドベースのトポロジーに変換するクロスプラットフォームの自動リメッシュツール。READMEにはGUI版の配布案内と、`--input`、`--output`、`--target-quads` などを指定するCLI例がある。

## 目的・背景

- READMEによると、Geogram、libigl、isotropicremesherなどのライブラリを基盤に構築されている。

## 依存関係

- ビルドにはC++14対応コンパイラ、Qt 5.15.2、TBBが必要。WindowsではTBBをソースからビルドする場合にCMake 3.12以降が必要と記載。MSYS2/MinGW-w64の手順ではQt 6を利用する。

## 実行条件

- READMEにはWindows、macOS、Linux向けのリリース配布形式（ZIP、DMG、AppImage）と起動手順が記載されている。ソースビルド手順も各OS向けに掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の配布版をOSに合わせて取得・展開し、Windowsは`autoremesher.exe`、macOSはDMG内のアプリ、LinuxはAppImageを実行する。CLI例では入力OBJ、出力OBJ、目標クワッド数などを指定する。手順の再現性や実機での動作は未確認。

## 変更履歴

- 2026-12-26: 初回登録
