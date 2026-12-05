---
name: "How to enable P2P on NVIDIA GeForce GPUs"
genre: "other"
url: "https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus"
repo: "Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus"
flags: ["unverified"]
risk_notes: "実験的なパッチ済みカーネルドライバーを読み込む手順で、READMEはマシン停止やGPUメモリ破損の可能性を明記している。カーネル更新・ロールバック手順は未実行とされる。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
stars: 83
forks: 9
open_issues: 0
size_kb: 1287
language: "Cuda"
created: "2026-11-23"
updated: "2026-11-23"
archived: false
license: "unknown"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/coffeecup2020/status/2124941768982446574"]
fetched_at: "2026-11-24T06:28:10.029816+00:00"
---

# How to enable P2P on NVIDIA GeForce GPUs

> 出典の確認日時: 2026-11-24 06:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Ubuntu上のNVIDIA GeForce GPU間でPCIe P2Pを有効にする手順を案内する。READMEによると、RTX 30向けにはパッチ済みカーネルモジュールを使い、Turingでは追加設定、Pascal・Voltaでは別手順を扱う。整合性確認やベンチマークの実行方法も案内している。

## 目的・背景

- 標準のGeForceドライバーではGPU間のpeer accessが無効で、GPU間コピーがホストRAMを経由するという説明に対し、P2Pを有効にするための構成と確認手順をまとめている。

## 依存関係

- README記載の主な構成はUbuntu 26.04、Ubuntu配布のNVIDIA 615 openドライバー、CUDA Toolkit 13.5。RTX 30向け手順では別リポジトリのパッチ済みカーネルモジュールをビルドする。Pascal・Volta向け手順はNVIDIA標準ドライバー580を使うとされる。

## 実行条件

- READMEの主手順はRTX 30向けで、BIOSのAbove 4G DecodingとResizable BAR、Secure Boot無効化、IOMMU passthroughなどを要求する。カード世代によって追加手順が異なる。パッチ済みカーネルドライバーの利用にはマシン停止やGPUメモリ破損のリスクがあるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の概要: BIOS設定を確認し、Ubuntu 26.04と指定のNVIDIA 615 openドライバー、CUDA Toolkit 13.5を用意する。指定コミットのパッチ済みモジュールをビルドし、設定後にudevルール等を調整してP2Pモジュールを読み込み、整合性確認を実行する。詳細な手順とカード別の例外はリポジトリ内のprocedure.md、turing.md、pascal-and-volta.mdを参照。

## 変更履歴

- 2026-12-05: 初回登録
