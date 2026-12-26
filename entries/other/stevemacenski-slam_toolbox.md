---
name: "slam_toolbox"
genre: "other"
url: "https://github.com/SteveMacenski/slam_toolbox"
flags: ["unverified"]
risk_notes: "READMEには依存関係と実行条件の具体的な一覧がありません。性能値はREADMEにあるプロジェクト側の説明で、独立した実測としては確認していません。"
repo: "SteveMacenski/slam_toolbox"
stars: 2832
forks: 761
open_issues: 50
size_kb: 67285
language: "C++"
created: "2018-05-15"
updated: "2026-12-16"
archived: false
license: "LGPL-2.1"
commits_30d: 10
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136678119956201602"]
fetched_at: "2026-12-26T23:11:22.788372+00:00"
---

# slam_toolbox

## 出来ること

- 2D SLAM向けのツール群。レーザースキャンとオドメトリを使った地図作成、保存済みpose graphの再読込・更新、地図を使った自己位置推定、地図なしのlidar odometry、同期・非同期マッピング、複数ロボットの分散マッピングなどをREADMEで説明しています。

## 目的・背景

- ロボットが環境の地図を作りながら位置を推定するためのROS 2向けSLAMライブラリです。READMEでは、pose graphとメタデータを保存して後のセッションで再利用し、地図を継続的に更新するlifelong mappingも説明しています。

## 依存関係

- README本文からは、必要な依存パッケージやバージョンの一覧を確認できません。

## 実行条件

- READMEはROS 2のSLAMライブラリとして紹介していますが、対応ディストリビューション、センサー要件、OS、導入手順の詳細は本文に記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された同期マッピングの流れは、slam_toolboxをROS nodeとして起動し、レーザースキャンとオドメトリのtopicを購読させます。スキャンとオドメトリからpose graphを構成し、スキャンマッチングでオドメトリを補正、loop closureが見つかった場合はpose graphを最適化します。推定したロボット姿勢からmap-to-odom transformと地図を出力します。具体的な起動コマンドや設定値はこのREADME本文では確認できません。

## 変更履歴

- 2026-12-26: 初回登録
