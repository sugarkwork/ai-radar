---
name: "webgpu-virtual-mesh"
genre: "3d-motion"
url: "https://github.com/ericflo/webgpu-virtual-mesh"
flags: ["unverified"]
risk_notes: "787 FPS、画質指標、圧縮率などの数値はREADMEに記載された作者の報告で、独立した実測としては確認していない。"
repo: "ericflo/webgpu-virtual-mesh"
stars: 385
forks: 48
open_issues: 3
size_kb: 14875
language: "TypeScript"
created: "2026-12-03"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 62
commits_90d: 68
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2129969186587783288"]
fetched_at: "2027-01-02T09:06:05.208887+00:00"
---

# webgpu-virtual-mesh

## 出来ること

- WebGPUアプリ向けに、メッシュを小さなクラスタへ分割し、カメラ表示に必要なクラスタをGPUメモリの範囲内でストリーミングするエンジン。READMEでは静的ファイルをHTTP Rangeで取得する構成と、独自シーンを渡して利用するライブラリAPIを説明している。

## 目的・背景

- READMEによると、多数の三角形を持つシーンを一括でVRAMへ読み込む方式や、粗いメッシュ全体を切り替えるLOD方式に代えて、画面上で必要なクラスタだけを扱うことを目的としている。

## 依存関係

- READMEの構成図では、ビルダーにC++20とOpenMP、実行側にWebGPU 1.0 Coreを使用している。

## 実行条件

- READMEはWebGPU対応のデスクトップまたはモバイルブラウザーを挙げ、Chrome、Edgeでのデモ利用を案内している。エンジンは静的HTTP/2配信からのRange取得を想定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには「Quick Start & Deployment」と「Use src/engine as a standalone library」の案内がある。提供されたREADME本文では該当する具体的なコマンドやコード手順を確認できないため、ここでは追加の手順を記載しない。

## 変更履歴

- 2027-01-02: 初回登録
