---
name: "Scene2Sound: Auditory-Grounded Soundscape Generation for 3D Gaussian Worlds"
genre: "article"
url: "https://masaki-lmd.github.io/scene2sound/"
published: "2026-08-01"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2135254006251360490"]
fetched_at: "2026-12-22T17:13:30.114920+00:00"
---

# Scene2Sound: Auditory-Grounded Soundscape Generation for 3D Gaussian Worlds

## テーマ

- 3D Gaussian Splatting（3DGS）シーンに、移動する聞き手の位置や向きに応じて空間化されるオブジェクトベースのサウンドスケープを与えるScene2Soundの研究紹介。

## 著者の主張

- 著者らの説明では、シーンを広く覆う視点を選び、各視点の画像から音を出しそうな物体を検出し、Gaussian set matchingで複数視点の検出を3Dインスタンスへ対応付ける。各音源に生成音声を割り当て、オブジェクトベース音響エンジンで聞き手の姿勢に応じてリアルタイムに空間化する。ページにはインタラクティブデモがあり、WASDで移動、マウスで視点操作、ヘッドフォン推奨と記載されている。空間的一貫性の評価指標とユーザー調査の結果も著者らが報告している。

## 裏取り・注意点

- 手法と評価結果は著者のプロジェクトページおよび論文要旨に記された説明であり、この登録では実機での再現や独立評価を行っていない。デモ操作はページに記載された手順。配布リポジトリのREADMEでは、既存キャッシュを使うデモはGPU不要とされる一方、新しいシーンの処理にはLinux x86-64、Python 3.10または3.11、Docker、NVIDIA Container Toolkit、NVIDIA GPUが必要と説明されている。モデル重みは同梱されず、SAM 3とStable Audio OpenはHugging Face上で利用条件への同意が必要。リポジトリREADMEは研究デモ素材と生成音声に利用上の制限も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者のプロジェクトページ](https://masaki-lmd.github.io/scene2sound/)（手法、デモ操作、評価に関する著者の説明）。[arXiv論文ページ](https://arxiv.org/abs/2608.00463)（公開日と要旨）。[作者の公式リポジトリREADME](https://github.com/masaki-lmd/scene2sound)（実行環境、デモ、モデル重み、利用条件）。

## 変更履歴

- 2026-12-22: 初回登録
