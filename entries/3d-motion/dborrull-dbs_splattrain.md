---
name: "DBS_SplatTrain"
genre: "3d-motion"
url: "https://github.com/dborrull/DBS_SplatTrain"
repo: "dborrull/DBS_SplatTrain"
license: "MIT"
stars: 4
language: "Python"
created: "2026-11-17"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 56
size_kb: 1140
archived: false
flags: ["unverified"]
risk_notes: "README記載のWindows環境（Nuke 17、RTX 4060 Ti 8 GB）以外での動作、各トレーナーの互換性や再現性は未確認。セット写真併用時の品質・所要時間に関する数値はREADME著者のテスト報告であり、独立検証ではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2125998021435658249"]
fetched_at: "2026-12-31T10:26:56.336607+00:00"
---

# DBS_SplatTrain

## 出来ること

- Nuke 17用ノード。既存ショットのプレート、CameraTrackerで解いたカメラ、トラッカー点群、任意の移動物マスクを使ってGaussian Splatを学習し、結果をトラックと同じワールド座標系で読み込む。学習処理はPostshot、Spirula、Brushのいずれかを別プロセスで実行し、出力は.ply。プレートは歪み補正済みである必要がある。

## 目的・背景

- READMEでは、Nukeで既にカメラトラック済みのショットについて、別アプリで再構成後に手動でカメラ合わせをする工程を避け、既存トラック座標系にGaussian Splatを戻す用途として説明されている。

## 依存関係

- Nuke 17のSplatノード、GeoImport、SplatRenderと、Postshot Studio、Spirula StudioまたはBrushのいずれかが必要。セット写真を使う場合はCOLMAPも必要。PythonはNuke付属のものを使い、別途Pythonのインストールは不要とREADMEに記載。

## 実行条件

- READMEの要件はWindows、Nuke 17、対応するトレーナー、トレーナーを実行できるGPU。作者がテストしたGPUはNVIDIA RTX 4060 Ti 8 GBで、テスト環境はWindowsのみ。PostshotはStudioライセンスが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubからリポジトリを取得して展開する。
2. install.batを実行するか、各トレーナーを用意してNukeのmenu.pyに nuke.pluginAddPath(".../DBS_SplatTrain/nuke")、import DBS_SplatTrain、DBS_SplatTrain.install_menu() を追加する。
3. Nukeを再起動し、ノードにplate、cam、CameraTrackerのpointsを接続する。必要なら移動物のalphaマスクをmaskへ接続する。
4. スクリプトを保存してExport + Trainを押す。完了後、ノードがsplat欄の.plyをカメラ視点で出力する。

## 変更履歴

- 2026-12-31: 初回登録
