---
name: "Splat Repair"
genre: "3d-motion"
url: "https://github.com/NicolasDrum/splat-repair"
repo: "NicolasDrum/splat-repair"
license: "Apache-2.0"
stars: 185
language: "Python"
created: "2026-11-16"
updated: "2026-12-17"
forks: 16
open_issues: 2
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 29
size_kb: 1606
archived: false
flags: ["unverified"]
risk_notes: "初期リリースで粗い部分があり、強い反復レリーフは手作業のパッチが必要になる場合があるとREADMEに記載。macOS対応はコミュニティがApple Siliconでテストし、Linuxは未テスト。Deep Fillの商用利用ではPlaces2データセットの条件確認が必要とREADMEに記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123891636145209596"]
fetched_at: "2026-12-26T04:44:08.459956+00:00"
---

# Splat Repair

## 出来ること

- Gaussian splatスキャンの不要部分を3Dブラシや選択ツールで指定し、削除、補修、書き出しができる。Fast Fillは穴の周囲の表面を当てはめ、近くのスプラットを複製する。Deep Fillはレンダリング画像をLaMaで補完し、結果をスプラットへ戻す。Clone Stampによる手動補修も利用できる。

## 目的・背景

- READMEでは、スキャンの不要部分を塗って指定し、その下の形状、色、視点依存の見え方を再構築するエディタとして説明されている。平面や緩やかな曲面は補修しやすく、強い反復レリーフは手作業の修正が必要になる場合がある。

## 依存関係

- Node.js 22以上、Python 3.10〜3.13が必要。Deep FillにはNVIDIA GPU、CUDA toolkit、MSVC build toolsが必要で、gsplatは初回利用時にコンパイルされる。Deep FillのセットアップではPyTorch、gsplat、LaMaを導入する。

## 実行条件

- Windows 10/11、またはApple Silicon搭載macOSに対応。Linuxは未テスト。macOSではエディタ、Fast Fill、Clone Stamp、選択ツールが利用できるが、Deep FillとClean upの一部機能はNVIDIA GPUが必要なため利用できない。PLY、splat、spz形式の読み書きに対応し、PLYは作業形式としてビット単位の往復を保つとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Git、Node.js、Pythonを用意して公式リポジトリを取得し、Windowsでは`splat-repair`フォルダで`install.cmd`、macOSでは`./install.sh`を実行する。Windowsは`app\start.cmd`、macOSは`app/start.sh`で起動。Deep Fillを使う場合は`install.cmd deep`を実行し、macOSではDeep Fillは利用できない。

## 変更履歴

- 2026-12-26: 初回登録
