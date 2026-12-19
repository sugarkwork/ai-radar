---
name: "RIFE"
genre: "video-gen"
url: "https://github.com/hzwer/ECCV2022-RIFE"
repo: "hzwer/ECCV2022-RIFE"
license: "MIT"
stars: 5787
language: "Python"
created: "2020-11-12"
updated: "2025-09-10"
forks: 589
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10991
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/shin11227/status/2134301136706539837"]
fetched_at: "2026-12-19T15:13:54.101357+00:00"
---

# RIFE

## 出来ること

- 動画または画像2枚の間に中間フレームを生成するフレーム補間プロジェクトです。READMEには動画の2倍・4倍補間、画像間の補間、任意時刻の補間が記載されています。READMEの説明では、exp=2の動画例は4倍補間、exp=2とfps=60の例はスローモーション出力で、音声は削除されます。

## 目的・背景

- ECCV 2022論文「Real-Time Intermediate Flow Estimation for Video Frame Interpolation」の実装として公開されています。READMEは、720pの2倍補間で2080Ti GPU上30+ FPSと説明しています。この速度はREADME記載の主張であり、独立した実測ではありません。

## 依存関係

- READMEには `pip3 install -r requirements.txt` による依存関係のインストール手順がありますが、添付READMEだけでは個々の依存パッケージやバージョンは確認できません。GPUを使うDocker実行には適切なGPUドライバーが必要と記載されています。

## 実行条件

- README記載のCLI手順はPython 3を使用します。動画入力には `inference_video.py`、画像入力には `inference_img.py` を使います。4Kなど高解像度の動画では `--scale=0.5` を推奨し、生成映像に乱れたパターンが出る場合は `--scale=2.0` を試すよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone git@github.com:megvii-research/ECCV2022-RIFE.git`、`cd ECCV2022-RIFE`、`pip3 install -r requirements.txt` を実行します。事前学習済みHDモデルを取得して展開し、`train_log/` に置いた後、動画を2倍補間する場合は `python3 inference_video.py --exp=1 --video=video.mp4`、4倍補間する場合は `python3 inference_video.py --exp=2 --video=video.mp4` を実行します。

## 変更履歴

- 2026-12-19: 初回登録
