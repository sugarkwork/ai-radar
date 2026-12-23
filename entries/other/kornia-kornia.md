---
name: "Kornia"
genre: "other"
url: "https://github.com/kornia/kornia"
flags: ["unverified"]
risk_notes: "性能値はREADME掲載の作者側ベンチマークに基づく。実用・再現性は独立検証していない。"
repo: "kornia/kornia"
stars: 12572
forks: 1613
open_issues: 124
size_kb: 117548
language: "Python"
created: "2018-08-22"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134044282961231970"]
fetched_at: "2026-12-23T12:49:54.027996+00:00"
---

# Kornia

## 出来ること

- 画像フィルタ、幾何変換、エッジ検出、データ拡張、特徴点検出・照合、カメラ幾何、セグメンテーションなどを扱う。多くの演算が微分可能。RANSACは勾配を計算しない。

## 目的・背景

- 画像処理や幾何演算をPyTorchの学習パイプラインに組み込み、バッチ処理やGPU上の演算を利用するためのライブラリ。

## 依存関係

- PyTorchを基盤とする。その他の必須パッケージと最低バージョンは添付READMEでは確認できない。

## 実行条件

- 入力テンソルのデバイスで演算する。READMEによると、RANSACのcompile=Trueによる全推定処理のコンパイルにはPyTorch 2.14以上が必要で、対象はCPUとCUDA。性能はハードウェアと処理内容に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyTorchの画像テンソルを用意し、READMEに示されたrotateにサンプルごとの角度を(B,)で渡す。ぼかしにはgaussian_blur2d(x, (9, 9), sigma)を使用し、sigmaを(B, 2)で指定する。導入コマンドは添付READMEに記載がない。

## 変更履歴

- 2026-12-23: 初回登録
