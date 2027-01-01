---
name: "DANIEL — Attention-Free Depth for Onboard Robot Navigation"
genre: "3d-motion"
url: "https://github.com/itaim18/DANIEL"
repo: "itaim18/DANIEL"
license: "unknown"
stars: 8
language: "Python"
created: "2026-11-24"
updated: "2026-11-25"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 27268
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・評価結果は著者の報告で、独立検証は確認していない。READMEではコードをMIT、モデルとデータをCC-BY-NC-4.0としているが、配布先ごとの現行ライセンス条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/tokufxug/status/2126135865324015739"]
fetched_at: "2027-01-01T10:45:45.615894+00:00"
---

# DANIEL — Attention-Free Depth for Onboard Robot Navigation

## 出来ること

- READMEによると、Depth Anything V2-Largeから蒸留した注意機構なしの深度ネットワークを使い、障害物の地面接地点スキャン、マップ生成、hybrid A*計画、pure pursuit制御、SLAMを構成する。Pi 5上のHailo-8L向け実行と、動画入力で深度・スキャン・マップ・計画を実行してコマンドログとデバッグ動画を出力する手順を掲載。

## 目的・背景

- READMEは、Hailo-8Lのint8推論で注意重みが量子化ステップ未満になりうる課題に対し、注意機構を使わない学生ネットワークへ蒸留して、オンボードのロボットナビゲーションを行う目的を説明している。27.1 FPS、AbsRel 0.269、シミュレーション評価などの数値は著者のREADME記載値であり、独立実測ではない。

## 依存関係

- READMEのQuick startでは huggingface_hub、numpy、opencv-python、onnxruntime のインストールを案内。Hailo-8L実機構成として Raspberry Pi 5、RealSense D435、PCA9685、Traxxas を挙げている。

## 実行条件

- README記載の動画実行例はPython 3、動画ファイル、ONNX Runtimeモデルを使用し、深度・スキャン・マップ・計画を実行する。Hailo実機では Raspberry Pi 5 と Hailo-8L、および README記載の車体・センサー構成を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/itaim18/DANIEL && cd DANIEL`、`pip install -U huggingface_hub numpy opencv-python onnxruntime`。続いて `hf download itaimizlish/daniel-student-depth student_v5_288x512.onnx --local-dir models` を実行し、`python3 onboard/avoid_drive.py --backend onnx --hef models/student_v5_288x512.onnx --video clip.mp4 --goal 3,0 --out run/` で動画を処理する。Hailo-8LではREADME記載のHEFを使い `--backend onnx` を省く。

## 変更履歴

- 2027-01-01: 初回登録
