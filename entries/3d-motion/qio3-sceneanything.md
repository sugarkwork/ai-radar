---
name: "SceneAnything skill"
genre: "3d-motion"
url: "https://github.com/qio3/SceneAnything"
repo: "qio3/SceneAnything"
license: "MIT"
stars: 12
language: "Python"
created: "2026-12-31"
updated: "2026-12-31"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 8446
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述ではWindows 11・Blender 5.2・PyTorch 2.6等で試用され、Linux/macOSは未テスト。報告された結果は作者による少数の初期試行で、独立検証は未確認。READMEにない利用条件や実行環境の詳細は不明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Machinedelusion/status/2139204283212222748"]
fetched_at: "2027-01-02T06:10:46.901526+00:00"
---

# SceneAnything skill

## 出来ること

- 動画から、カメラ・重力・スケールを確認したうえで、個別に編集できる名前付きオブジェクトでBlenderシーンを構築する手順を提供する。形状はジオメトリとして作り、動画で見えない内容は推定として印を付ける。READMEでは通常の編集可能な`.blend`を出力すると説明している。

## 目的・背景

- 動画のフレームを箱などの表面に貼る近道は撮影経路から外れると破綻しやすいため、カメラ解決と数値検査を先に行い、複数のオブジェクトとしてシーンを作る設計。作者は初期試行で、撮影経路上と経路外の見え方を盲検比較し、変更の採否を決めたと報告している。結果は作者報告であり、独立実測ではない。

## 依存関係

- README記載の依存は、`requirements.txt`のPythonライブラリ、Blender、深度推定と輪郭抽出用のCUDA対応NVIDIA GPU、およびCUDAビルドのPyTorch。モデル重みは初回利用時にダウンロードされ、1つあたり1〜2 GBと記載されている。個別ライブラリの完全な一覧はREADME本文にない。

## 実行条件

- READMEではWindows 11、Blender 5.2、PyTorch 2.6、2026年12月時点のPythonパッケージでテストしたと記載。Linux/macOSは未テスト。GPUメモリは1280×720で約4 GBが目安とされる。推奨入力はカットのない連続した5〜20秒の移動撮影。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Codeで`/plugin marketplace add qio3/SceneAnything`、続けて`/plugin install scene-anything@scene-anything`を実行するか、`skills/scene-anything`を`~/.claude/skills/`へコピーする。2. リポジトリをcloneし、`pip install -r requirements.txt`を実行する。3. Blenderと、深度・輪郭抽出を使う場合はCUDA対応NVIDIA GPUおよびCUDA版PyTorchを用意する。4. エージェントに「Rebuild `clip.mp4` as an editable Blender scene.」のように依頼する。

## 変更履歴

- 2027-01-02: 初回登録
