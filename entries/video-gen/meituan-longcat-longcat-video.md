---
name: "LongCat-Video"
genre: "video-gen"
url: "https://github.com/meituan-longcat/LongCat-Video"
repo: "meituan-longcat/LongCat-Video"
license: "MIT"
stars: 9969
language: "Python"
created: "2025-10-25"
updated: "2026-11-15"
forks: 1781
open_issues: 98
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 1376808
archived: false
flags: ["unverified"]
risk_notes: "README記載の環境構築・生成手順は実機で再現確認していない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ai_hakase_/status/2122164008639742316"]
fetched_at: "2026-12-20T15:31:49.346810+00:00"
---

# LongCat-Video

## 出来ること

- 公式READMEはLongCat-Videoを13.6Bパラメータの動画生成モデルと説明し、テキストからの動画生成、画像からの動画生成、動画の続きの生成を挙げている。またLongCat-Video-Avatar 1.6を、音声駆動の人物動画生成向けフレームワークとして紹介している。これらはREADMEに記載された機能説明で、独立した性能評価ではない。

## 目的・背景

- READMEによると、LongCat-Videoは複数の動画生成タスクを単一モデルで扱う基盤モデルとして公開された。LongCat-Video-Avatar 1.6については、Avatar 1.5を基にした更新版として記載されている。

## 依存関係

- READMEのQuick StartにはPython 3.10、PyTorch 2.6.0+cu124、torchvision 0.21.0+cu124、torchaudio 2.6.0、FlashAttention 2.7.4.post1、requirements.txt、librosa、ffmpeg、requirements_avatar.txtの導入手順がある。CUDA版に合わせてPyTorchのインストール設定を行うよう記載されている。

## 実行条件

- READMEの例はconda環境でPython 3.10を使い、CUDA 12.4向けPyTorch wheelを指定している。FlashAttention-2はモデル設定で有効とされ、導入後にFlashAttention-3またはxformersへ設定変更できるとの記載がある。必要なGPU性能や実行時のメモリ要件は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、公式リポジトリをmainブランチでcloneし、Python 3.10のconda環境を作成して有効化する。その後、CUDA環境に合わせてPyTorchを導入し、ninja、psutil、packaging、flash_attn==2.7.4.post1を導入、requirements.txtをインストールする。Avatar用にはconda-forgeからlibrosaとffmpegを導入し、requirements_avatar.txtをインストールする。モデルのダウンロード先としてREADMEは各Hugging Faceモデルページを案内している。

## 変更履歴

- 2026-12-20: 初回登録
