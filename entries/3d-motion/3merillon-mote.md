---
name: "mote.gs"
genre: "3d-motion"
url: "https://github.com/3merillon/mote"
repo: "3merillon/mote"
stars: 289
forks: 26
open_issues: 3
size_kb: 4057
language: "TypeScript"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Machinedelusion/status/2134736342726615462"]
fetched_at: "2026-12-21T03:48:43.763033+00:00"
---

# mote.gs

## 出来ること

- 密度場からGaussian splatsをその場で生成し、地球規模の惑星から小石まで描画するWebGPUエンジンです。作者は、事前の撮影・学習を使わず、地面の三角形や描画時のソートも使わないと説明しています。これらの機能・性能の説明は公式READMEに記載された内容です。

## 目的・背景

- READMEによると、一般的なsplat rendererが事前に撮影・学習したシーンを描くのに対し、moteは描画時にGPU上で密度場から各splatを生成します。

## 依存関係

- 実行にはWebGPU対応GPUと、atomic-vec2u-min-max、subgroups、texture-formats-tier1、float32-filterableのWebGPU機能が必要です。READMEではshader-f16は不要としています。ビルドにはNode 24が必要です。

## 実行条件

- デスクトップ版ChromeまたはEdge 157以降が必要です。READMEではFirefox、Safari、スマートフォンは現時点で実行できないとしています。GPUメモリは1920×1080時に約5 GB（地面データ領域が3.8 GB）と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した作業ディレクトリで、PowerShellから `npm install`、続けて `npm run dev` を実行します。その後、README記載のローカルURLをブラウザで開きます。静的サイトの生成には `npm run build` を実行します。

## 変更履歴

- 2026-12-21: 初回登録
