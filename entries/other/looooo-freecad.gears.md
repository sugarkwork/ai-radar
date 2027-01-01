---
name: "FreeCAD Gears"
genre: "other"
url: "https://github.com/looooo/freecad.gears"
repo: "looooo/freecad.gears"
license: "GPL-3.0"
stars: 384
language: "Python"
created: "2014-04-08"
updated: "2026-12-08"
forks: 123
open_issues: 78
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 31584
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2138442010910474241"]
fetched_at: "2027-01-01T02:38:29.322625+00:00"
---

# FreeCAD Gears

## 出来ること

- FreeCAD用の歯車ワークベンチ。インボリュート、サイクロイド、ベベル、ウォーム、タイミング、ランタン、クラウン歯車を作成でき、READMEには歯車パラメーターの調整機能が記載されています。

## 目的・背景

- FreeCAD上で各種歯車をパラメーター指定して作成するためのワークベンチです。

## 依存関係

- README記載の要件はFreeCAD 1.0以上（旧環境では0.16以上）、FreeCADで使用するPython 3.8以上、Pythonパッケージのnumpy、scipy、sympyです。jupyterとmatplotlibは任意です。

## 実行条件

- FreeCADのAddon Managerから「Gears」または「FCGear」を検索してインストールする方法、またはFreeCADと同じPython/pipを使ってpip install freecad.gearsを実行する方法がREADMEに記載されています。FreeCADではGearワークベンチに切り替えて歯車を作成し、プロパティパネルでパラメーターを調整します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- FreeCADでTools → Addon Managerを開き、「Gears」または「FCGear」を検索してInstall。Gearワークベンチに切り替え、新規ドキュメントでツールバーから歯車を作成してプロパティパネルで調整します。Pythonから使う場合はREADMEの例に従い、FreeCADとfreecad.gears.commandsを読み込み、CreateInvoluteGear.create()で作成後、歯数などを設定してドキュメントを再計算します。

## 変更履歴

- 2027-01-01: 初回登録
