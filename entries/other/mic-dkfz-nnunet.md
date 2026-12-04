---
name: "nnU-Net"
genre: "other"
url: "https://github.com/MIC-DKFZ/nnUNet"
repo: "MIC-DKFZ/nnUNet"
stars: 9088
forks: 2530
open_issues: 20
size_kb: 10489
language: "Python"
created: "2019-04-17"
updated: "2026-11-25"
archived: false
license: "Apache-2.0"
commits_30d: 58
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120219688974110859"]
fetched_at: "2026-11-30T05:42:19.858981+00:00"
---

# nnU-Net

## 出来ること

- データセットを解析してデータセットフィンガープリントを作成し、適したU-Netの構成を設定する。前処理、学習、モデル選択、推論までのワークフローを提供する。2D・3Dデータ、任意のチャネル定義、複数の画像形式に対応するとREADMEに記載されている。

## 目的・背景

- 主に生体医用画像の教師ありセマンティックセグメンテーション向け。新しいセグメンテーション手法を研究する際のベースラインや開発フレームワークとしても位置付けられている。READMEは、データセット固有の前処理とネットワーク構成への適応を説明している。

## 依存関係

- READMEのクイックインストール手順では、先に利用するハードウェア向けのPyTorchをインストールし、その後 `pip install nnunetv2` を実行する。保存先ディレクトリなどを含む全設定はInstallation and setupを参照するよう案内されている。

## 実行条件

- READMEに記載されたクイックインストールはPythonパッケージ `nnunetv2` を使用する。対応ハードウェアや詳細な環境条件はREADME本文だけでは特定できないため、Installation and setupを確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するハードウェア向けにPyTorchをインストールし、`pip install nnunetv2` を実行する。自分のデータでの実行はGetting Started、データ準備はPrepare a dataset、学習はTrain models、推論はRun inferenceの各ガイドを参照する。

## 変更履歴

- 2026-12-04: 初回登録
