---
name: "MAME"
genre: "other"
url: "https://github.com/mamedev/mame"
repo: "mamedev/mame"
license: "unknown"
stars: 10845
language: "C++"
created: "2013-11-11"
updated: "2026-12-27"
forks: 2741
open_issues: 1140
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1958842
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124510714974920809"]
fetched_at: "2026-12-27T02:48:21.630693+00:00"
---

# MAME

## 出来ること

- ヴィンテージのコンピューター、ビデオゲーム機、計算機、アーケードゲームを対象に、ハードウェアの動作を記述・再現する多目的エミュレーションフレームワーク。

## 目的・背景

- READMEでは、失われつつあるソフトウェア史を保存するため、ハードウェアとその機能を記録することを目的としている。ソフトウェアを動かせることは、再現したハードウェアの記述の正確さを検証する手段として位置づけられている。

## 依存関係

- READMEには、最近のmacOSでビルドする場合はXcode（コマンドラインツールを含む）とSDL 2.0が必要と記載されている。ほかの環境の詳細な前提条件は、READMEからは確認できない。

## 実行条件

- READMEにはUNIX系（Linux、macOSを含む）でのビルド例として `make` と `make SUBTARGET=tiny` が記載されている。Windows向けにはMinGW-w64ベースのビルド環境が案内され、Visual Studio用ファイル生成例として `make vs2022`、msbuildによるビルド例として `make vs2022 MSBUILD=1` が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UNIX系環境で全体をビルドする例は `make`。対応システムの一部に絞ったビルド例は `make SUBTARGET=tiny`。macOSの前提条件やLinuxディストリビューション別の詳細は、READMEが案内する公式コンパイル文書を参照。

## 変更履歴

- 2026-12-27: 初回登録
