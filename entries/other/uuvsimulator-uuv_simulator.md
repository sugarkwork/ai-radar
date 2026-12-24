---
name: "UUV Simulator"
genre: "other"
url: "https://github.com/uuvsimulator/uuv_simulator"
repo: "uuvsimulator/uuv_simulator"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは研究用プロトタイプであり、本番利用向けではないと説明している。最終更新は2023-08-08で、直近30日・90日のコミットは0件。安全に関わる用途では要件と適用規格への適合を確認するようREADMEに記載がある。 GitHub APIでライセンスを確認できていません。"
stars: 891
forks: 378
open_issues: 116
size_kb: 75226
language: "Python"
created: "2016-07-13"
updated: "2023-08-08"
archived: true
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133988163697680857"]
fetched_at: "2026-12-24T06:11:59.355008+00:00"
---

# UUV Simulator

## 出来ること

- Gazebo上での無人潜水機シミュレーション向けROSパッケージ群。水中ビークルの運動方程式、スラスタ、フィンの揚力・抗力、海流、センサーのプラグインを備える。AUV・ROV向けコントローラー、遠隔操縦ノード、海洋波シェーダーやシナリオ、車両モデルもREADMEに列挙されている。

## 目的・背景

- EU ECSELプロジェクトSWARMs向けに開発された研究用プロトタイプ。READMEは本番利用向けではないと説明している。

## 依存関係

- READMEのバイナリインストール手順では、対象ROSディストリビューションのros-<distro>-desktop-fullを事前にインストールする。AUV向け effort allocation algorithm はCasADiベースと記載されている。

## 実行条件

- READMEがリリース対象として挙げるROSディストリビューションはKinetic、Lunar、Melodic。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象ROSディストリビューションのros-<distro>-desktop-fullを導入後、README記載の例に従って `sudo apt install ros-melodic-uuv-simulator` のように対応するディストリビューション名のパッケージをインストールする。ソースからの導入手順はREADMEからリンクされたインストール資料を参照する。

## 変更履歴

- 2026-12-24: 初回登録
