---
name: "MotionLCM"
genre: "3d-motion"
url: "https://github.com/Dai-Wenxun/MotionLCM"
repo: "Dai-Wenxun/MotionLCM"
license: "unknown"
stars: 469
language: "Python"
created: "2024-04-06"
updated: "2026-09-23"
forks: 19
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6546
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録で、実用性・再現性は未確認。READMEはPython 3.10.12、PyTorch 1.13.1でテストしたと記載し、元の環境はRTX 3090としている。より新しいGPUではPyTorch/CUDA更新が必要な場合がある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134166851764514836"]
fetched_at: "2026-12-22T11:20:28.654965+00:00"
---

# MotionLCM

## 出来ること

- 公式READMEは、テキストと制御信号を使った人体動作生成、動作再構成、テキストから動作への生成、動作制御を案内している。MotionLCMは潜在表現上のMotion ControlNetと初期動作による制御を用いると説明されている。READMEのデモ例には、HumanML3Dテストデータの軌跡を使う制御がある。

## 目的・背景

- READMEによると、既存のテキスト条件付き動作生成における空間・時間制御の実行効率の課題に対し、潜在拡散モデルを基にしたMotion Latent Consistency Modelを導入し、1回または少数回の推論で生成する方式を提案している。リアルタイムの生成効率と制御性能は著者らの説明であり、ここでは独立に検証していない。

## 依存関係

- READMEのQuick Startではrequirements.txtの導入に加え、ffmpeg、git-lfs、GloVe、T2M評価器、T5、SMPLモデル、事前学習済みモデル、HumanML3Dデータセットを準備する手順を示している。

## 実行条件

- READMEはPython 3.10.12とPyTorch 1.13.1でテストしたと記載。元のセットアップはRTX 3090でテストされ、新しいGPUではPyTorch/CUDAの更新が必要な場合があるとしている。README記載のmatplotlib 3.3.4はPython 3.10用wheelがなく、ソースビルドにC++コンパイラとFreeType tarball取得のネットワーク接続が必要。Python 3.9なら事前ビルドwheelを利用できるとの注記がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startに従い、Conda環境を作成して有効化し、requirements.txtを導入する。ffmpegとgit-lfsを用意し、README掲載のprepareスクリプトで依存素材・事前学習済みモデルを取得する。HumanML3Dデータセットを配置し、必要ならprepare/prepare_tiny_humanml3d.shを実行する。テキスト動作生成は `python demo.py --cfg configs/motionlcm_t2m.yaml --example assets/example.txt`、動作制御は `python demo.py --cfg configs/motionlcm_control_s.yaml` で実行する。これはREADME記載手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
