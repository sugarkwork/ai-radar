---
name: "LiveTalking"
genre: "video-gen"
url: "https://github.com/lipku/LiveTalking"
flags: ["unverified"]
risk_notes: "元投稿の「多路推流」（複数経路への同時配信）は、確認したREADMEでは明記されていません。対応する配信先や条件は不明です。READMEの性能値や商用利用に関する記述は作者側の説明で、独立した検証結果ではありません。"
repo: "lipku/LiveTalking"
stars: 12033
forks: 1977
open_issues: 244
size_kb: 49824
language: "Python"
created: "2023-12-19"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/tantanyuli/status/2120975922304016577"]
fetched_at: "2026-12-21T01:12:03.549500+00:00"
---

# LiveTalking

## 出来ること

- READMEは、ER-NeRF、MuseTalk、Wav2Lip、Ultralight-Digital-Humanの対応、音声クローン、発話中断、WebRTC・RTMP・仮想カメラ出力などを機能として挙げています。LLM連携は任意の構成として説明されています。

## 目的・背景

- READMEでは、テキストまたは音声でアバターを駆動し、音声と口の動きを同期してリアルタイム配信するエンジンと説明されています。用途例としてバーチャル配信、AI客服、教育、大型ディスプレイでの案内などを挙げています。これらはREADMEに記された用途・説明です。

## 依存関係

- READMEの導入例はConda、Python 3.12、PyTorch 2.9.1、torchvision 0.24.1、torchaudio 2.9.1、CUDA 12.8とrequirements.txtを使用します。CUDAが異なる場合は対応するPyTorch版を選ぶよう案内しています。

## 実行条件

- READMEはUbuntu 22.04、Python 3.12、PyTorch 2.9.1、CUDA 12.8でテストしたと記載しています。起動時はサーバーのTCP 8010とUDP 1–65536を開放するよう案内しています。性能表とGPU推奨もREADME記載の値であり、独立測定ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、リポジトリをcloneし、Conda環境を作成して有効化します。CUDA 12.8の場合はREADME記載のPyTorchパッケージをインストールし、LiveTalkingディレクトリでrequirements.txtをインストールします。モデルファイルwav2lip256.pthをmodels/に置いてwav2lip.pthへ改名し、wav2lip256_avatar1.tar.gzを展開してdata/avatars/へ配置した後、`python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1`で起動します。

## 変更履歴

- 2026-12-21: 初回登録
