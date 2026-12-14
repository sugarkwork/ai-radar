---
name: "OpenHouse 3D"
genre: "other"
url: "https://github.com/yunfanye/openhouse-3d"
repo: "yunfanye/openhouse-3d"
license: "MIT"
stars: 146
language: "Python"
created: "2026-09-26"
updated: "2026-09-26"
forks: 19
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 46896
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/dextune/status/2121566317744443893"]
fetched_at: "2026-12-14T21:36:39.268226+00:00"
---

# OpenHouse 3D

## 出来ること

- 公式READMEによると、不動産掲載写真をもとにBlenderで住宅・敷地・周辺道路の手続き的な3Dモデルを構築し、写真ごとのカメラからのレンダー、連続ウォークスルー動画、元写真とレンダーを並べた比較動画を作成できます。カメラ解決、建築形状、家具・景観、レンダリング、動画出力の機能が説明されています。

## 目的・背景

- 写真から住宅の3D再構築と映像制作を行うためのモデリングツールキットです。ワンクリックの写真から3Dへのサービスやフォトグラメトリではありません。人またはAIコーディングエージェントが写真を読み、間取りや開口部などを解釈して住宅パッケージを作り、ライブラリが形状・レンダリング・動画制作を扱います。見えない形状は推定となり、測量済みの調査資料ではありません。

## 依存関係

- READMEではBlenderに`bpy`が含まれると説明されています。Python依存関係は別の仮想環境にインストールし、メディアツール向けに`imageio-ffmpeg`がFFmpegを提供します。

## 実行条件

- README記載の要件はBlender 5.2.x（5.2.1でテスト）、Python 3.9以上、Gitです。APIキーは不要とされています。テンプレートの小規模レンダーは写真、ダウンロードしたテクスチャ、保存済み`.blend`ファイルなしで実行できます。例示コマンドはPOSIXシェル向けで、WindowsおよびGPU選択はセットアップ文書を参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、仮想環境を作成して開発用依存関係をインストールし、`ARCHVIZ_PYTHON`を設定します。続いて`python tools/new_house.py my_house --title "My house"`でテンプレートを作成し、Blenderをバックグラウンド実行して`--house my_house --cam hero --samples 16 --scale 25 --no-polish --device CPU`を指定します。出力例は`houses/my_house/output/renders/hero.png`です。掲載写真から制作する場合は、写真と権利の一覧・寸法・不確実な仮定を記録し、間取りとカメラを解決してから形状を調整する工程が示されています。

## 変更履歴

- 2026-12-14: 初回登録
