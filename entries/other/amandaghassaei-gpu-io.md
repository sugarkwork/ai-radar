---
name: "gpu-io"
genre: "other"
url: "https://github.com/amandaghassaei/gpu-io"
repo: "amandaghassaei/gpu-io"
license: "MIT"
stars: 1493
language: "TypeScript"
created: "2020-11-03"
updated: "2024-01-31"
forks: 60
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24605
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/0xnoonez/status/2119394796741546311"]
fetched_at: "2026-11-23T06:16:35.882797+00:00"
---

# gpu-io

> 出典の確認日時: 2026-11-23 06:15 UTC ～ 2026-11-23 06:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- WebGLを使ったGPU計算ワークフローを構成し、物理シミュレーション、粒子・エージェントベースシミュレーション、セルオートマトン、画像処理、汎用GPU計算などに利用できます。WebGLキャンバスへの直接描画や、操作性を高める機能も備えるとREADMEは説明しています。

## 目的・背景

- 低レベルなWebGLの詳細を扱う負担を減らし、GPU計算アプリケーションを組み立てやすくすることが目的です。WebGL状態管理、シェーダーとプログラムのキャッシュ、ブラウザーやハードウェア間の差異への対処を行うとREADMEに記載されています。

## 依存関係

- READMEに記載された導入方法はnpmパッケージ `gpu-io` のインストール、またはHTMLへの `gpu-io.js` / `gpu-io.min.js` の読み込みです。

## 実行条件

- WebGL 2.0向けに設計され、WebGL 1.0へのフォールバックもあるとREADMEに記載されています。実際に利用できるWebGL機能や性能はブラウザーとハードウェアに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install gpu-io` を実行し、`GPUComposer`、`GPULayer`、`GPUProgram` をインポートします。READMEの例ではcanvasを用意して `GPUComposer` とデータ層・計算プログラムを作成し、`composer.step()` で計算と描画を行います。

## 変更履歴

- 2026-12-05: 初回登録
