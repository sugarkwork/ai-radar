---
name: "InfiniteTalk"
genre: "video-gen"
url: "https://github.com/MeiGen-AI/InfiniteTalk"
repo: "MeiGen-AI/InfiniteTalk"
license: "Apache-2.0"
stars: 8585
language: "Python"
created: "2025-08-14"
updated: "2026-05-22"
forks: 1484
open_issues: 174
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 235442
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:52:32.822289+00:00"
---

# InfiniteTalk

## 出来ること

- 公式READMEは、音声を入力として動画の口の動きを同期し、頭部の動き・姿勢・表情も音声に合わせて生成するモデルと説明しています。画像と音声を入力する画像から動画への生成にも使えるとしています。長時間生成、MultiTalkより少ない手や身体の歪み、より高いリップシンク精度もREADME上の作者側の主張です。独立した性能検証結果としては扱いません。

## 目的・背景

- 公式READMEでは、従来の吹き替え手法が主に唇の同期を扱うのに対し、InfiniteTalkは頭部・身体の姿勢・表情も音声に合わせる疎フレーム動画吹き替えフレームワークとして紹介されています。

## 依存関係

- README記載の導入依存には、Python 3.10、PyTorch 2.4.1、torchvision 0.19.1、torchaudio 2.4.1、xformers 0.0.28、flash-attn 2.7.4.post1、requirements.txt内のパッケージ、librosa、FFmpegが含まれます。PyTorch関連の例はCUDA 12.1用インデックスを指定しています。

## 実行条件

- READMEの環境構築例はconda環境を作成し、PyTorch関連パッケージをCUDA 12.1向けに導入する手順です。FFmpegはconda-forgeまたはyumでの導入例があります。モデル準備ではWan2.1-I2V-14B-480P、chinese-wav2vec2-base、MeiGen-InfiniteTalkの重みを挙げています。OSや必要VRAMの具体的な要件は、確認できたREADME記載範囲では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、(1) Python 3.10のconda環境を作成して有効化、(2) CUDA 12.1向けPyTorch一式とxformersを導入、(3) misaki[en]、ninja、psutil、packaging、wheel、flash-attnを導入、(4) requirements.txt、librosa、FFmpegを導入します。続いてREADMEのモデル表にある3種類のモデルを準備し、例としてhuggingface-cli download Wan-AI/Wan2.1-I2V-14B-480P --local-dir ./weights/ を実行します。これはREADME記載の手順であり、ここでは実機での動作を確認していません。

## 変更履歴

- 2026-12-22: 初回登録
