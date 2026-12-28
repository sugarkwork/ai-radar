---
name: "SPARROW"
genre: "other"
url: "https://github.com/microsoft/SPARROW"
repo: "microsoft/SPARROW"
license: "MIT"
stars: 83
language: "Python"
created: "2025-10-16"
updated: "2026-12-22"
forks: 22
open_issues: 3
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 27
size_kb: 17982
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130542965529751998"]
fetched_at: "2026-12-28T18:47:38.576156+00:00"
---

# SPARROW

## 出来ること

- カメラトラップ、音響モニター、環境センサーから画像・音声・環境データを収集し、Raspberry Pi 5上でONNX Runtimeを使って画像・音響の検出、種の分類、イベント認識を行う構成。オフライン時のデータ記録と接続復旧後の同期、衛星通信を介したクラウドまたはオンプレミスへの送信もREADMEに記載されている。

## 目的・背景

- 遠隔地の野生生物・生物多様性モニタリングを支援する、太陽光電源を想定したエッジ計算システム。リポジトリはデータ収集、端末上の推論、電源管理、テレメトリー、安全な送信を担うSPARROWクライアントを含む。

## 依存関係

- READMEでは、PyTorch WildlifeモデルをONNXにエクスポートし、Raspberry Pi 5上のONNX Runtimeで実行すると説明。サービスはDockerで動作し、Docker Composeで構成する。

## 実行条件

- 現行READMEの対象ハードウェアはRaspberry Pi 5で、8 GBモデルを推奨。NVIDIA Jetson対応は現行版の対象外で、READMEはJetson対応の最終リビジョンとして59f7351を案内している。推奨部品や代替部品の互換性条件はREADMEのBOMおよび組立案内を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting Startedに従い、推奨BOMを確認してハードウェアを組み立てる。その後、README記載のソフトウェア設定手順に進む。ここで提供されたREADME本文の範囲には、具体的なインストール・起動コマンドが含まれていない。

## 変更履歴

- 2026-12-28: 初回登録
