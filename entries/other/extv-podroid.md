---
name: "Podroid"
genre: "other"
url: "https://github.com/ExTV/Podroid"
repo: "ExTV/Podroid"
license: "GPL-2.0"
stars: 4072
language: "Kotlin"
created: "2026-03-16"
updated: "2026-12-02"
forks: 279
open_issues: 31
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 26
size_kb: 34687
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2133289307909800128"]
fetched_at: "2026-12-25T17:47:09.170157+00:00"
---

# Podroid

## 出来ること

- READMEによると、Android端末上でAlpine Linuxの仮想マシンを動かし、Podman、Docker、LXCを利用できます。内蔵ターミナル、X11デスクトップ表示、SSH、ポート転送、USBパススルー、ゲストとAndroid間のブリッジ、コンテナのバックアップ機能も記載されています。

## 目的・背景

- root権限なしでAndroid端末上にLinux環境を用意し、LinuxコンテナやGUIアプリを使うことを目的としたプロジェクトです。

## 依存関係

- READMEでは、仮想マシンにQEMUを使う構成と、対応するpKVM端末でのAVFハードウェアアクセラレーションを説明しています。UMLバックエンドは実験的な選択肢として記載されています。ビルドにはDockerとAndroid SDK/NDKが必要とされています。

## 実行条件

- README記載の対象はAndroid 8以降のarm64端末です。pKVMを利用するAVFバックエンドは対応端末に限られます。実機での動作はこの確認では検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHub ReleasesからAPKを入手してインストールし、アプリで「Start VM」を押して「Ready!」になったらターミナルを開く、という流れです。READMEには起動後の例として `podman run --rm alpine echo "hello from a container"` が掲載されています。

## 変更履歴

- 2026-12-25: 初回登録
