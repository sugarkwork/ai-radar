---
name: "ISS Mimic"
genre: "3d-motion"
url: "https://github.com/ISS-Mimic/Mimic"
repo: "ISS-Mimic/Mimic"
stars: 498
forks: 34
open_issues: 66
size_kb: 611065
language: "Python"
created: "2016-11-08"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 30
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2135341824097280363"]
fetched_at: "2026-12-22T13:05:26.825257+00:00"
---

# ISS Mimic

## 出来ること

- NASAのLightstreamerから取得するテレメトリに合わせ、3DプリントしたISS模型の太陽電池パドルとラジエーターを動かす。READMEによると12軸の動作に対応し、テレメトリを表示するダッシュボードも備える。低精細版のSTLは3D_Printingに収録され、高精細版は作業中とされている。

## 目的・背景

- 実際のISSの動きを模型で再現し、教育や展示に活用するプロジェクト。Mimic、Mini Mimic、Edu Mimicの3種類が紹介されている。

## 依存関係

- Pi側はPythonとKivy、Arduino側はC++を使用する。可動模型にはArduino、ステッピングモーターまたはサーボモーター、3Dプリント部品が必要。詳細な部品表と配線はREADMEからリンクされたHardware Wikiを参照。

## 実行条件

- READMEの起動手順はRaspberry Pi向け。ライブ表示にはNASAのLightstreamerへの接続が必要。模型の駆動にはArduinoとモーターの接続が必要。OSやPythonの具体的なバージョンは添付READMEに記載されていない。MITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`git clone --depth 1 https://github.com/ISS-Mimic/Mimic.git` で取得する。`cd ~/Mimic` で移動し、`python setup.py` を実行する。続いて `cd ~/Mimic/Pi/`、`python GUI.py` でダッシュボードを起動する。模型の組み立てと配線はHardware Wikiを参照。

## 変更履歴

- 2026-12-22: 初回登録
