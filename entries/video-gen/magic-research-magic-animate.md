---
name: "MagicAnimate"
genre: "video-gen"
url: "https://github.com/magic-research/magic-animate"
repo: "magic-research/magic-animate"
stars: 10899
forks: 1066
open_issues: 109
size_kb: 25448
language: "Python"
created: "2023-11-21"
updated: "2025-08-29"
archived: false
license: "BSD-3-Clause"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134307201367896568"]
fetched_at: "2026-12-21T19:23:52.297014+00:00"
---

# MagicAnimate

## 出来ること

- 公式READMEはMagicAnimateを「Temporally Consistent Human Image Animation using Diffusion Model」と説明している。人の画像をアニメーション化する用途が記載されている。

## 目的・背景

- READMEには2023年12月4日に推論コードとGradioデモを公開したとある。

## 依存関係

- README記載の前提条件はPython 3.8以上、CUDA 11.3以上、ffmpeg。環境はcondaでenvironment.yamlから作成する方法、またはpipでrequirements.txtを導入する方法が示されている。

## 実行条件

- READMEの手順では、Stable Diffusion V1.5、MSE-finetuned VAE、MagicAnimateのチェックポイントを取得して指定のディレクトリ構成に配置する。推論は単一GPU向けにscripts/animate.sh、複数GPU向けにscripts/animate_dist.shを実行する。ローカルGradioデモは単一GPU向けにpython3 -m demo.gradio_animate、複数GPU向けにpython3 -m demo.gradio_animate_distを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) Stable Diffusion V1.5とMSE-finetuned VAE、MagicAnimateチェックポイントを取得する。2) 指定されたpretrained_models以下の構成に配置する。3) Python 3.8以上、CUDA 11.3以上、ffmpegを用意し、conda env create -f environment.yaml と conda activate manimate を実行するか、pip3 install -r requirements.txt を実行する。4) bash scripts/animate.sh で単一GPU推論を実行する。

## 変更履歴

- 2026-12-22: 初回登録
