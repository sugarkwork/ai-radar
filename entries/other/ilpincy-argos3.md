---
name: "ARGoS"
genre: "other"
url: "https://github.com/ilpincy/argos3"
repo: "ilpincy/argos3"
license: "unknown"
stars: 324
language: "C++"
created: "2012-11-05"
updated: "2026-10-05"
forks: 131
open_issues: 33
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 30228
archived: false
flags: ["unverified"]
risk_notes: "READMEは2019年11月26日付。Windowsは非対応と記載されている。最新環境での実用・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:27:23.050082+00:00"
---

# ARGoS

## 出来ること

- 大規模なロボット群をシミュレーションする物理ベースのシミュレーター。READMEは、マルチスレッドでモジュール化された構成、複数の物理エンジンの同時利用、空間領域ごとに異なる物理エンジンを割り当てる機能を挙げている。数千台のロボットを実時間より短時間で物理精度を保ってシミュレーションできるというベンチマーク結果もREADMEに記載されているが、ここでは独立検証していない。

## 目的・背景

- ロボット群の大規模シミュレーション向け。ソースからビルドする手順と、CMakeによるビルド設定がREADMEに掲載されている。

## 依存関係

- ソースビルドにはLinuxまたはMac OS X、Linuxではg++ 5.4以上、Mac OS Xではclang 3.1以上、CMake 3.5.1以上が必要とREADMEに記載。シミュレーターのビルドにはFreeImage 3.15以上が必要。OpenGL GUIはQt 5.5以上、freeglut 2.6.0以上と、Debian系ではlibxi-dev、libxmu-devが見つかった場合にビルドされる。Luaラッパーの作成にはLua 5.3が必要。

## 実行条件

- READMEではMicrosoft Windowsはソースビルドの対応OS外とされている。LinuxまたはMac OS X向けの要件と手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース取得後、`cd argos3`、`mkdir build_simulator`、`cd build_simulator`、`cmake ../src`、`make` の順でシミュレーターをビルドする手順がREADMEにある。ビルド済みソースツリーから実行する場合は、`build_simulator`で`source setup_env.sh`を実行し、`core`へ移動して`./argos3 -q all`を実行する。

## 変更履歴

- 2027-01-01: 初回登録
