---
name: "Open Revisualizer"
genre: "3d-motion"
url: "https://github.com/waleedsworld/open-revisualizer"
repo: "waleedsworld/open-revisualizer"
license: "MIT"
stars: 14
language: "Python"
created: "2026-11-22"
updated: "2026-12-05"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 215820
archived: false
flags: ["unverified"]
risk_notes: "画質・速度の数値はREADME記載の作者報告で、独立実測ではない。学習手順の実用性・再現性は未確認。デモシーンはREADMEによればArgoverse 2由来でCC BY-NC-SA 4.0（非商用）だが、リポジトリのコードライセンスMITとは別条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131335693091893324"]
fetched_at: "2026-12-27T18:01:32.737522+00:00"
---

# Open Revisualizer

## 出来ること

- 走行車両の7台のサラウンドカメラ、LiDAR、姿勢データなどから、静的背景約150万Gaussianと45台の動的車両を含む3Dシーンを再構成し、SparkとThree.jsを使ってWebGL2ブラウザーで再生する。記録済みの軌跡に沿った車両の動き、視点変更、シーク、シーン内の地点をクリックして移動先にする操作を備える。READMEには、Splat表示に加えてDifix3D+による1ステップの画像変換表示も記載されている。

## 目的・背景

- 車載カメラ映像から作ったシーンを、記録時とは異なる仮想カメラ視点で再生・操作できるオープンなビジュアライザー。README記載のデモはArgoverse 2 SensorのMiami走行ログを使った約10.5秒のシーン。

## 依存関係

- ブラウザー表示はSpark、Three.js、WebGL2を利用する。独自シーンの学習・再構成にはdrivestudioなどを含むGPU処理パイプラインが記載されている。READMEはビューアーのQuick startにビルド工程やGPUは不要と説明している。

## 実行条件

- リポジトリをcloneし、`python3 -m http.server 8765 -d web`を実行してブラウザーで開く。READMEはラップトップのブラウザーで60 fpsと述べるが、対象環境や独立測定は示されていない。シーン独自作成には別途学習パイプラインが必要で、READMEはRTX 4090を使ったデモ学習例を記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: デモシーン由来データ: CC BY-NC-SA 4.0。非商用。（出典: https://github.com/waleedsworld/open-revisualizer）
商用利用: 対象: リポジトリ内のMITライセンス対象ソフトウェア。商用利用可。コピー、改変、配布、サブライセンス、販売が許可される。著作権表示と許諾表示をソフトウェアのコピーまたは実質的部分に含める条件。デモシーン等の第三者素材にはこの判断を適用しない。fetched_at: 2026-12-28（出典: https://github.com/waleedsworld/open-revisualizer/blob/main/LICENSE）
クレジット表記: 対象: リポジトリ内のMITライセンス対象ソフトウェア。クレジット掲載の指定はないが、ソフトウェアのコピーまたは実質的部分に著作権表示と許諾表示を含める必要がある（ライセンス文の同梱条件）。表示内容はLICENSE記載の “Copyright (c) 2026 Waleed Ajmal” とMIT許諾文。第三者素材の表示条件は別途確認が必要。fetched_at: 2026-12-28（出典: https://github.com/waleedsworld/open-revisualizer/blob/main/LICENSE）
対応ファイル形式: 対象: READMEおよびシーン形式資料に明記されたプロジェクトのコード・シーンデータ形式。コード例として `.js`（`revisualizer.js`）と `.py`（Pythonスクリプト）、シーンデータとして `.ply`、`.spz`、`.splat`、`.ksplat`、`.sog`、`.json`、`.jpg`、`.png` を記載。形式仕様に対応版の記載は確認できない。fetched_at: 2026-12-28（出典: https://github.com/waleedsworld/open-revisualizer/blob/main/docs/SCENE_FORMAT.md）

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneして`cd open-revisualizer`、`python3 -m http.server 8765 -d web`を実行し、ローカルサーバーをブラウザーで開く。クリックで移動先指定、ドラッグで視点回転、ホイールでズーム、Spaceで再生・一時停止、左右矢印でシーク、`1`–`4`または`V`でカメラ表示を切り替える。独自シーンの作成手順はREADMEから`train/README.md`へ案内されている。

## 変更履歴

- 2026-12-27: 初回登録
