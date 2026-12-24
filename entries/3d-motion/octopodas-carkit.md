---
name: "carKit"
genre: "3d-motion"
url: "https://github.com/octopodas/carKit"
repo: "octopodas/carKit"
license: "MIT"
stars: 21
language: "Python"
created: "2026-12-15"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 22583
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133774947973804112"]
fetched_at: "2026-12-24T12:17:04.471400+00:00"
---

# carKit

## 出来ること

- 車両の寸法や形状を編集し、Blenderでモデルをビルドできます。ビューアで形状を確認して、GLB、接触影、Blenderファイルを出力できます。出力にはメッシュ、マテリアル、テクスチャが含まれます。READMEによると、アセットにはドライバー、スケルトン、アニメーションクリップ、ゲームコードは含まれません。

## 目的・背景

- 車両ごとに独立したソースファイルを持ち、寸法から作成する、図面を参照する、または新しいボディ生成処理を書くためのローカル制作環境です。配布リポジトリにはClassic Saloonが1モデル含まれます。

## 依存関係

- README記載の必須環境はPython 3.10以降、Cyclesおよび同梱glTFエクスポーターを使うBlender 5.x、Node.js 22以降、npmです。任意のシステムPythonパッケージはrequirements.txtに記載され、Blender側には独自のNumPyがあると説明されています。

## 実行条件

- READMEではLinux上のPython 3.12、Blender 5.2.2 LTS、Node.js 24.4でテストしたと記載しています。BlenderがPATHにない場合はBLENDER環境変数で実行ファイルを指定します。ビルドはCPUで実行され、ブラウザーから開始した処理のログはbuild/<id>.logに保存されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`npm ci`、`python3 car.py doctor`、`python3 car.py view`の順です。ビューアを開いた後、New modelで車両名、初期プロポーション、寸法、塗装色を設定し、Build modelを実行します。既存のClassic Saloonをビルドする例は`python3 car.py build classic-saloon --draft`です。

## 変更履歴

- 2026-12-24: 初回登録
