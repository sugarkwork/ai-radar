---
name: "MultiTalk"
genre: "video-gen"
url: "https://github.com/MeiGen-AI/MultiTalk"
flags: ["unverified"]
risk_notes: "添付READMEはインストール手順の途中で切れており、推論コマンド、必要VRAMの詳細、OS対応は確認できない。性能は作者の説明に基づく。"
repo: "MeiGen-AI/MultiTalk"
stars: 3054
forks: 502
open_issues: 153
size_kb: 21741
language: "Python"
created: "2025-05-28"
updated: "2026-05-22"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:51:00.222732+00:00"
---

# MultiTalk

## 出来ること

- 作者によれば、複数の音声ストリーム、参照画像、プロンプトから、音声に同期した口の動きを伴う会話動画を生成する。単独・複数人物、歌唱、漫画キャラクター、480p・720p出力、最大15秒の動画をサポートすると説明している。

## 目的・背景

- 人物間の会話や動作をプロンプトで制御する音声駆動の動画生成フレームワーク。研究報告とモデル重みへのリンクが公式READMEに掲載されている。

## 依存関係

- READMEの環境構築例はConda、Python 3.10、PyTorch 2.4.1、torchvision 0.19.1、torchaudio 2.4.1、xformers 0.0.28を使用する。

## 実行条件

- 掲載されたPyTorchの導入例はCUDA 12.1用の配布インデックスを使用する。作者は単一RTX 4090での480p生成を報告している。OSと最低VRAMは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある環境構築手順。
```bash
conda create -n multitalk python=3.10
conda activate multitalk
pip install torch==2.4.1 torchvision==0.19.1 torchaudio==2.4.1 --index-url https://download.pytorch.org/whl/cu121
```
xformers 0.0.28の導入も指定されているが、添付ではインデックスURLが途中で切れている。完全な導入・推論手順は公式READMEを参照。

## 変更履歴

- 2026-12-23: 初回登録
