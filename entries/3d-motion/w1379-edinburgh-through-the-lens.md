---
name: "Edinburgh Through the Lens — Blender 愛丁堡老城三維重建"
genre: "3d-motion"
url: "https://github.com/w1379/Edinburgh-Through-the-Lens"
repo: "w1379/Edinburgh-Through-the-Lens"
license: "MIT"
stars: 328
language: "Python"
created: "2026-12-12"
updated: "2026-12-15"
forks: 41
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 38528
archived: false
flags: ["unverified"]
risk_notes: "READMEは地図・高程・フォント・材質・音素材に個別のライセンスがあるとしているが、同梱の第三者素材一覧・規約は今回の確認資料に含まれていない。各素材の利用条件は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132271856711537002"]
fetched_at: "2026-12-26T20:55:59.941573+00:00"
---

# Edinburgh Through the Lens — Blender 愛丁堡老城三維重建

## 出来ること

- READMEによると、BlenderとPythonでWaverley BridgeからRoyal Mileまでの街並みを再構築し、同じ街区ジオメトリを使った静帧用・カメラリール用の編集可能なBlenderプロジェクトを作成できる。READMEは14点の静帧と14台のアニメーションカメラを説明している。

## 目的・背景

- 愛丁堡旧市街の街路、高低差、橋、砂岩の立面、石段、屋根などを再構築する作品・制作プロジェクト。READMEはOpenStreetMapとScottish Public Sector LiDARをデータ源として挙げ、静帧・運鏡のための街区モデルだと説明している。

## 依存関係

- README記載の構築手順では、リポジトリのrequirements.txtをPython pipで導入し、素材取得にpython tools/assets.py fetchを実行する。個別のPython依存パッケージ名やバージョンは、確認したREADME本文には記載されていない。

## 実行条件

- README記載の条件はPython 3.12とBlender 5.2 LTS。例示コマンドはWindows PowerShell向けで、blenderがPATHにある場合はBLENDER環境変数の設定を省略できる。READMEはCyclesの標準ワークフローがDLSSアドオンなしで動くと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows PowerShell例：1) 必要なら$env:BLENDERにBlender実行ファイルを設定、2) python -m pip install -r requirements.txt、3) python tools/assets.py fetch、4) python tools/build.py prepare、5) python tools/build.py prints、6) python tools/build.py preview --view 01。静帧用blendを開いてF12で現在のカメラをレンダーできるとREADMEにある。カメラリールはpython tools/build.py reelで構築し、blend内の1〜1000フレームを確認する手順が記載されている。

## 変更履歴

- 2026-12-26: 初回登録
