---
name: "Loxi-Edit"
genre: "video-gen"
url: "https://github.com/Soul-AILab/Loxi-Edit"
repo: "Soul-AILab/Loxi-Edit"
license: "Apache-2.0"
stars: 675
language: "Python"
created: "2026-12-07"
updated: "2026-12-09"
forks: 29
open_issues: 3
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 33317
archived: false
flags: ["unverified"]
risk_notes: "投稿者は重みをApache-2.0と説明しているが、提示されたREADME本文ではモデル重み自体のライセンス条件を確認できない。リポジトリのライセンス表示と重みの利用条件は区別が必要。性能値はREADME記載の主張で、独立実測は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2132522756805713963"]
fetched_at: "2026-12-26T14:56:00.936483+00:00"
---

# Loxi-Edit

## 出来ること

- 単一の参照画像を使い、ライブ動画ストリームの演者をキャラクターに置き換える1.3B・4ステップの自己回帰拡散モデルとして説明されています。READMEは、演者の動き・表情・シーンを保つことを目的として記載しています。性能・品質の記述はREADME上の報告で、独立実測ではありません。

## 目的・背景

- ライブ動画向けの参照画像ベースのキャラクター置換を目的とするリポジトリです。ファイル入力の推論エントリーポイントとブラウザデモを提供するとREADMEにあります。

## 依存関係

- READMEの手順ではPython 3.10、CUDA対応環境、requirements.txt、SoX・FFmpeg・OpenSSL、SageAttention v2.2.0、vLLM 0.11.0を使用します。推論例で--mxfp8を使う場合はlightx2v_kernelも必要です。Webデモにはdemo/requirements.txtが必要で、FFmpegはlibx264対応とされています。

## 実行条件

- README記載の推論例はCUDAを直接選択し、チェックポイント、駆動動画、参照画像、出力先を指定します。チェックポイントはhigh_noise_model、low_noise_model、Wan2.1_VAE.pthを含むディレクトリ構成で、replace.npzはリポジトリルートに置く説明です。解像度は幅・高さとも16の倍数とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿ってPython 3.10のCUDA環境を用意し、基本依存関係、SageAttention、vLLMを導入します。モデルチェックポイントを用意し、`python eval_loxi_edit.py --height 832 --width 480 --ckpt_dir MODEL_PATH --video assets/dance.mp4 --image assets/girl_half.png --output output.mp4 --mxfp8 --fuse_qkv --once`を実行します。`--video`は駆動動画、`--image`は参照キャラクター画像です。

## 変更履歴

- 2026-12-26: 初回登録
