---
name: "OpenCap Core"
genre: "3d-motion"
url: "https://github.com/opencap-org/opencap-core"
repo: "opencap-org/opencap-core"
license: "Apache-2.0"
stars: 412
language: "Python"
created: "2022-10-04"
updated: "2026-12-14"
forks: 266
open_issues: 57
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 24795
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順はWindows 10およびUbuntu向け。ローカル実行にはCUDA対応GPU（最低4GB、設定により8GBまたは24GB）、OpenSim 4.4、Python 3.9などが記載されている。別ソース由来の動画向けユーティリティは開発中とされ、利用可能時期は不明。投稿文の腰椎・椎間板圧力に関する数値や挙動は、このREADMEでは確認できない。実用性・再現性は独立確認していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/thegreatest_sv/status/2126385819086729300"]
fetched_at: "2027-01-02T09:45:43.705754+00:00"
---

# OpenCap Core

## 出来ること

- 2つ以上の動画から3Dマーカー位置と人体の運動学（関節角度）を推定し、OpenSim形式で出力する。READMEによると、これらの出力を使った kinetics（力学量）の計算は opencap-processing リポジトリで行える。READMEはOpenCapの機能として説明しているが、ここでは独立した動作確認をしていない。

## 目的・背景

- スマートフォン動画から3D人体運動の力学を得るOpenCapパイプライン。READMEは、iOS端末で撮影してクラウド処理する方法、OpenCapアプリで収録した動画をローカルで再処理する方法、他の同期動画をローカル処理する方法を挙げている。別ソース由来の動画向けユーティリティは開発中と記載されている。

## 依存関係

- READMEのローカル導入手順にはAnaconda、Python 3.9のconda環境、OpenSim 4.4、Visual Studio Community 2022（Desktop development with C++）、requirements.txtのPython依存関係、ffmpegとOpenPoseのビルドが記載されている。TensorFlowのGPU対応にはNVIDIAドライバー、CUDA Toolkit 11.2、cuDNN 8.1.0を記載。

## 実行条件

- READMEの案内対象はWindows 10とUbuntu。最低要件としてCUDA対応GPUのメモリ4GB以上。クラウドパイプラインで使うOpenPose設定には8GB、高解像度設定には24GB以上が必要と記載されている。GPUや設定によって実行可能なOpenPose設定が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにあるローカル導入の概要：Anacondaを用意し、リポジトリをfork・cloneしてPython 3.9のconda環境を作成。OpenSim 4.4、Visual Studio Community 2022のC++開発機能、必要に応じてGPU用ドライバー・CUDA・cuDNNを導入し、`python -m pip install -r requirements.txt`を実行する。ffmpegとOpenPoseを所定の場所に配置してffmpegをPATHに追加する。OpenCapアプリの収録データを再処理する場合は、認証設定後、`Examples/reprocessSession.py`にセッションIDと姿勢推定設定を指定して実行する。

## 変更履歴

- 2027-01-02: 初回登録
