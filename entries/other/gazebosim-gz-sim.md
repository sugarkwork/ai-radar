---
name: "Gazebo Sim"
genre: "other"
url: "https://github.com/gazebosim/gz-sim"
repo: "gazebosim/gz-sim"
license: "Apache-2.0"
stars: 1595
language: "C++"
created: "2020-04-15"
updated: "2026-11-25"
forks: 534
open_issues: 691
commits_30d: 47
commit_cadence: "daily"
commits_90d: 95
size_kb: 248979
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119803446295699789"]
fetched_at: "2026-11-25T10:18:51.837325+00:00"
---

# Gazebo Sim

> 出典の確認日時: 2026-11-25 10:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ロボットや環境のシミュレーション向けに、複数の物理エンジン、3D描画、レーザー・カメラ・IMU・GPSなどのセンサーとノイズモデル、プラグイン、GUI、コマンドライン操作を提供するとREADMEに記載されています。

## 目的・背景

- READMEでは、Gazebo Simをオープンソースのロボットシミュレーターと説明しています。Gazebo Classicを基に開発され、Gazeboプロジェクトの一部です。

## 依存関係

- READMEは物理、描画、センサー、GUI、通信の各機能について、Gazebo Physics、Gazebo Rendering、Gazebo Sensors、Gazebo GUI、Gazebo Transportを挙げています。

## 実行条件

- インストール後、コマンドラインから `gz sim` で起動し、オプションは `gz sim -h` で確認できます。READMEによるとWindowsではサーバーとGUIを別々の端末で起動し、両端末でCondaと `install\setup.bat` を読み込む必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のgetting started guideまたはインストールチュートリアルに従って導入し、`gz sim` を実行します。Windowsでは `gz sim -s <other args>` と `gz sim -g <other args>` を別々の端末で実行します。

## 変更履歴

- 2026-12-05: 初回登録
