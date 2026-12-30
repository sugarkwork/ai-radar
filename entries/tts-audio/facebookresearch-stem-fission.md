---
name: "Stem Fission"
genre: "tts-audio"
url: "https://github.com/facebookresearch/stem-fission"
repo: "facebookresearch/stem-fission"
license: "MIT"
stars: 608
language: "Python"
created: "2026-12-23"
updated: "2026-12-29"
forks: 53
open_issues: 4
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 31
archived: false
flags: ["unverified"]
risk_notes: "READMEの品質評価や速度に関する記述は作者側の説明で、独立した実測として確認していない。投稿本文の聴取評価値と約150万曲に関する説明は、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138153117707300999"]
fetched_at: "2026-12-30T08:41:51.608053+00:00"
---

# Stem Fission

## 出来ること

- 楽曲からボーカル、ドラム、ベース、その他の楽器を分離する。孤立したボーカル音源を入力してリバーブを分離するモデルも含む。v1-Largeとv1-Smallは4ステムを出力し、dereverb-v1-Largeはボーカルとリバーブを出力する。READMEではv1-Smallを小型モデルとして説明し、v1-Largeのおよそ40倍速いとしている。

## 目的・背景

- READMEによると、Stem Fissionは音源分離モデルで、リポジトリには参照用の推論コードが含まれる。推論速度はチューニング済みカーネルでさらに最適化できるが、それらのカーネルはリポジトリに含まれない。

## 依存関係

- README記載の導入方法はuvを使う。Python 3.11以降が必要。WAVはそのまま読み込める。FLACやMP3など他形式を読むにはTorchCodecに必要なシステムライブラリの導入が必要。モデル重みは初回利用時にHugging Faceからダウンロードされる。

## 実行条件

- GPUを強く推奨。READMEの表ではv1-Largeはbf16でVRAM 7 GB、v1-Smallは4 GBが必要とされる。必要な重みの保存容量はそれぞれ4.1 GB、1.8 GB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission でCLIを導入し、stem-fission song.wav を実行する。既定では separated/song/ 以下に vocals.wav、drums.wav、bass.wav、other.wav が32-bit floatで出力される。Pythonからは StemSeparator.from_pretrained("v1-Large", stems=["vocals", "other"]) を使ってモデルを読み込み、separator.separate(waveform, sample_rate) で分離できる。

## 変更履歴

- 2026-12-30: 初回登録
