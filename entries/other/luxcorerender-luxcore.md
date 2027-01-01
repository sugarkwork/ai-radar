---
name: "LuxCoreRender / LuxCore"
genre: "other"
url: "https://github.com/LuxCoreRender/LuxCore"
repo: "LuxCoreRender/LuxCore"
license: "Apache-2.0"
language: "C++"
created: "2017-11-22"
updated: "2027-01-01"
forks: 187
open_issues: 108
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 173390
archived: false
stars: 1397
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137691565443420666"]
fetched_at: "2027-01-01T18:08:21.835557+00:00"
---

# LuxCoreRender / LuxCore

## 出来ること

- READMEはLuxCoreRenderを、光の輸送をモデル化する物理ベースのレンダリングエンジンと説明している。LuxCoreはC++およびPython APIで、オープンソースおよび商用アプリケーションで利用できると記載されている。

## 目的・背景

- READMEによると、LuxCoreRenderは物理ベースの方程式で光輸送をモデル化し、幅広い光学現象を扱うことを目的としている。

## 依存関係

- ビルドにはGit、Python 3、Conan、CMakeが必須。LinuxおよびMacOSではpatchelfも必須。Windowsではビルド用にvcvarsall.batでコマンドラインを設定する必要がある。OS別のツールチェーン要件はWindowsがMSVC 194x以降、LinuxがGCC 14、MacOS ArmがXcode 15.4。

## 実行条件

- README記載のビルド例は、リポジトリを取得してfor_v2.10へ切り替え、make deps、makeを実行する。ビルド後のRelease版では、Linux/MacOSで./out/install/Release/bin/luxcoreui scenes/cornell/cornell.cfg、Windowsでout\\install\\Release\\bin\\luxcoreui scenes\\cornell\\cornell.cfgを実行する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick buildに従い、git clone https://github.com/LuxCoreRender/LuxCore.git、cd LuxCore、git checkout for_v2.10、make deps、makeを実行する。詳しいビルド手順はREADMEが案内するWikiを参照。

## 変更履歴

- 2027-01-01: 初回登録
