---
name: "Solv3R demo"
genre: "model-serving"
url: "https://github.com/filliptm/solv3r-demo"
repo: "filliptm/solv3r-demo"
license: "Apache-2.0"
stars: 25
language: "unknown"
created: "2026-11-09"
updated: "2026-11-09"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 2759
archived: false
flags: ["unverified"]
risk_notes: "モデルの利用条件はデモコードのApache-2.0ライセンスと異なります。READMEによると、Solv3Rの重みは非商用の研究・評価用途のみ、SHARPのチェックポイントは研究用途のみです。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Machinedelusion/status/2119700435577782311"]
fetched_at: "2026-11-23T21:17:31.463581+00:00"
---

# Solv3R demo

> 出典の確認日時: 2026-11-23 21:16 UTC ～ 2026-11-23 21:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Solv3RモデルをGPUで実行し、ソルバーの進行に伴うカメラ移動、点群の収束、状態変化を表示します。画像・動画・Webカメラを入力でき、点群やカメラ情報のダウンロード、Gaussian splatsの生成、学習に使わない視点でのスコア表示にも対応するとREADMEに記載されています。

## 目的・背景

- Solv3Rの公開モデルを使った3D再構成を、処理の進行や結果を確認しながら試すためのWebアプリです。

## 依存関係

- README記載のセットアップでは、Solv3RおよびSHARPのコードをクローンし、重みを初回使用時に取得します。Gaussian splatsの生成にはgsplatを使用します。

## 実行条件

- Windows、NVIDIA GPUと最近のドライバー、uv、Node.js 18以降、gitが必要です。Gaussian splatsの生成にはPyTorchと一致するCUDA Toolkit 12.8およびVisual StudioのC++ツールも必要とREADMEに記載されています。Linux/macOSは手動セットアップ後にrun.shを使う案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順は、リポジトリをcloneし、`demo/setup.ps1`を一度実行してから`demo/run.ps1`を実行する方法です。起動後に開くURLはREADMEの取得内容で非公開として省略されています。

## 変更履歴

- 2026-12-05: 初回登録
