---
name: "SolveSpace"
genre: "other"
url: "https://github.com/solvespace/solvespace"
repo: "solvespace/solvespace"
license: "GPL-3.0"
stars: 4313
language: "C++"
created: "2015-03-26"
updated: "2027-01-01"
forks: 623
open_issues: 288
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 23702
archived: false
flags: ["unverified"]
risk_notes: "元投稿はコードによる設計を述べていますが、添付READMEではSolveSpaceのコード入力による設計手順を確認できません。READMEに記載がないことを理由に、非対応とは判断していません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137603878090608729"]
fetched_at: "2027-01-01T22:21:23.174378+00:00"
---

# SolveSpace

## 出来ること

- 公式READMEでは、SolveSpaceをパラメトリック2D/3D CADツールと説明しています。

## 目的・背景

- パラメトリックな2D/3D CADを扱うためのプロジェクトです。

## 依存関係

- ソースからビルドする場合、READMEのLinux向け手順ではGit、CMake、zlib、libpng、cairo、freetypeなどを挙げています。GUIビルドには選択するインターフェースに応じてGTK 3、GTK 4、またはQt 6と、OpenGLおよびOpenGL GLUが必要です。

## 実行条件

- READMEにはWindows、macOS、Linux向けの配布・ビルド方法があります。公式リリースパッケージはmacOS 10.6以降の64-bitとWindows Vista以降の32-bit向けと記載されています。LinuxではFlatpakまたはSnapでの導入方法も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでソースからビルドする場合は、リポジトリを取得してサブモジュールを初期化し、依存関係を用意した後、`mkdir build`、`cd build`、`cmake .. -DCMAKE_BUILD_TYPE=Release -DENABLE_OPENMP=ON`、`make`を実行します。GUI設定を変える場合はREADME記載のCMakeオプションを指定します。

## 変更履歴

- 2027-01-01: 初回登録
