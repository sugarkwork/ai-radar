---
name: "unitree_mujoco"
genre: "other"
url: "https://github.com/unitreerobotics/unitree_mujoco"
repo: "unitreerobotics/unitree_mujoco"
license: "BSD-3-Clause"
stars: 1349
forks: 447
open_issues: 71
size_kb: 94495
language: "C++"
created: "2021-11-01"
updated: "2026-09-07"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:14:42.645922+00:00"
---

# unitree_mujoco

## 出来ること

- Unitree SDK2とMuJoCoを基にしたロボットシミュレーター。READMEによると、C++版とPython版があり、Unitree SDK2、unitree_ros2、unitree_sdk2_pythonで開発した制御プログラムをシミュレーターに統合できます。現行版の対応は低レベル開発向けで、主にシミュレーションから実機へのコントローラー検証用と説明されています。

## 目的・背景

- Unitreeロボット向け制御プログラムをシミュレーション環境で扱い、シミュレーションから実機開発へ移行するためのプロジェクトです。実機での動作や移行結果はこのREADMEだけでは独立確認されていません。

## 依存関係

- C++版はlibyaml-cpp-dev、libspdlog-dev、libboost-all-dev、libglfw3-dev、unitree_sdk2、MuJoCoが必要とREADMEに記載されています。Python版はunitree_sdk2_python、mujoco、pygameを導入する手順があります。

## 実行条件

- READMEにはUbuntu系のaptとPython 3を使う導入例があります。C++版・Python版の双方でGo2を起動する例が示されています。対応ロボット、メッセージ型、DDS設定は版やロボットに依存し、READMEでは現行版は低レベル開発向けとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- C++版の例: 依存パッケージとunitree_sdk2を導入し、MuJoCoリリースを`~/.mujoco`に展開して`simulate/mujoco`へリンクした後、`cd unitree_mujoco/simulate && mkdir build && cd build && cmake .. && make -j4`を実行します。起動例は`./unitree_mujoco -r go2 -s scene_terrain.xml`です。Python版はREADME記載の手順でunitree_sdk2_python、`mujoco`、`pygame`を導入し、`cd ./simulate_python && python3 ./unitree_mujoco.py`で起動します。いずれもREADMEの手順であり、ここでは実行検証していません。

## 変更履歴

- 2026-12-21: 初回登録
