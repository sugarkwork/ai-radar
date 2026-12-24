---
name: "Warehouse digital twin"
genre: "3d-motion"
url: "https://github.com/Erol444/warehouse-digital-twin"
repo: "Erol444/warehouse-digital-twin"
license: "MIT"
stars: 144
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 30
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 30071
archived: false
flags: ["unverified"]
risk_notes: "README記載の処理速度・追跡性能は作者による報告で、独立実測ではない。利用環境での再現性や精度は未確認。Roboflow Cloud Streamingの利用は従量課金で、料金はREADME記載の標準レートを参照。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tokufxug/status/2135909592358125829"]
fetched_at: "2026-12-24T17:20:15.520202+00:00"
---

# Warehouse digital twin

## 出来ること

- 倉庫の複数の天井魚眼カメラ映像を使い、人物とフォークリフトを検出してカメラ間で追跡するデモ。録画映像を再生速度で処理するほか、RTSP/RTSPS入力に対応するとREADMEに記載。Blenderでシーンを構築し、Rerunで追跡結果を表示する。

## 目的・背景

- 倉庫全体と複数カメラの注釈付き映像を表示し、重複するカメラ映像間で同じ追跡IDを確認できるデモとして説明されている。READMEは、録画データを用いるデモと実カメラ入力の設定方法を掲載している。

## 依存関係

- READMEの標準手順ではGit、uv、Blender 5.1が必要。Python 3.11をuvで導入し、`uv sync --frozen`を実行する。ライブ推論はRoboflow Cloud Streamingを利用し、プレビュー実行権限のあるRoboflow APIキーが必要。既存の2クラスモデルを使う場合は`person`と`forklift`のクラス名を指定する。

## 実行条件

- 準備には数GBの空き容量が必要。録画デモでは36本の動画を確認し、魚眼レンズ共有、SIFT特徴点照合、バンドル調整を行ってBlenderシーンを構築するとREADMEに記載。実カメラ入力には解像度、内部パラメータ、歪み、カメラ位置と床面ホモグラフィまたは実測対応点が必要。例示モデルはシミュレーション魚眼で学習されており、実映像で検出とキャリブレーションを確認するよう説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`uv python install 3.11`、`uv sync --frozen`、`uv run --frozen warehouse --prepare-only`を実行して準備する。その後、Roboflow APIキーを設定して`uv run --frozen warehouse --deploy`を実行し、例えば`uv run --frozen warehouse --cameras F19 F35 --seconds 15`で録画カメラを処理する。プレビューは従量課金。

## 変更履歴

- 2026-12-24: 初回登録
