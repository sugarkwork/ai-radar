---
name: "Buzz"
genre: "other"
url: "https://github.com/chidiwilliams/buzz"
repo: "chidiwilliams/buzz"
stars: 23583
forks: 1770
open_issues: 22
size_kb: 50586
language: "Python"
created: "2022-09-24"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 32
commits_90d: 74
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/lwssfxhj/status/2135126917221326922"]
fetched_at: "2026-12-22T01:52:38.182814+00:00"
---

# Buzz

## 出来ること

- 公式READMEによると、音声・動画ファイルやYouTubeリンクの文字起こし、マイク入力のリアルタイム文字起こし、文字起こし結果の翻訳、TXT・SRT・VTT形式への書き出しに対応する。Whisperを利用し、CUDA、Apple Silicon、Vulkan向けのバックエンドも記載されている。

## 目的・背景

- 個人のコンピューター上で音声をオフラインで文字起こし・翻訳するツールとして紹介されている。

## 依存関係

- PyPIから導入する場合、READMEはffmpegのインストールとPython 3.12環境を案内している。NVIDIA GPUを使う場合は、PyPI版向けにCUDA対応のtorch等を導入する手順もある。

## 実行条件

- README記載のPyPI手順はPython 3.12環境を前提とする。macOS版はApple siliconが必要で、Intel Mac対応の最終版として1.4.5が挙げられている。Windows、Linux向けの配布方法も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyPI版は、ffmpegをインストールし、Python 3.12環境で `pip install buzz-captions` を実行してから `python -m buzz` で起動する。READMEに記載された手順であり、この候補では実機での動作確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
