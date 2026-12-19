---
name: "Audio Separator"
genre: "tts-audio"
url: "https://github.com/nomadkaraoke/python-audio-separator"
repo: "nomadkaraoke/python-audio-separator"
license: "MIT"
stars: 1580
language: "Python"
created: "2023-06-30"
updated: "2026-12-14"
forks: 226
open_issues: 41
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 9
size_kb: 159933
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2133979103867064342"]
fetched_at: "2026-12-19T02:18:06.356760+00:00"
---

# Audio Separator

## 出来ること

- 公式READMEは、音声ファイルをボーカル、伴奏、ドラム、ベース、ピアノ、ギターなど複数のステムに分離できると説明している。ノイズ除去やエコー・リバーブ除去も可能としている。WAV、MP3、FLAC、M4Aなどの形式に対応すると記載されている。

## 目的・背景

- READMEによると、このPythonパッケージはUltimate Vocal Remover用に学習されたモデルを使った音声ステム分離を、CLIまたはPythonプロジェクトへの組み込みで利用するもの。カラオケ動画制作は代表的な利用例として紹介されている。

## 依存関係

- READMEにはPyTorchおよびONNX Runtimeを使う構成が記載されている。GPU利用時はCUDA 11.8または12.2、Apple SiliconではPyTorch 2.13以上3未満（高速化経路の検証済み基準は2.13）、WindowsのDirectMLは実験的なコミュニティ対応とされている。

## 実行条件

- CPUのみ、NVIDIA CUDA、Apple SiliconのMPS/CoreML、実験的なWindows AMD/Intel GPU向けDirectML、およびDockerの手順がREADMEにある。Apple Siliconの高速化にはmacOS Sonoma以降とM1以降が必要と記載。各環境での実動作は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CPU環境は `pip install "audio-separator[cpu]"`、NVIDIA GPU環境は `pip install "audio-separator[gpu]"` でインストールする。READMEのDocker例では、入力ファイルがあるディレクトリで `docker run -it -v \`pwd\`:/workdir beveradb/audio-separator input.wav` を実行する。GPU用Dockerイメージでは `--gpus all` と `beveradb/audio-separator:gpu` を使う。これらはREADME記載の手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-19: 初回登録
