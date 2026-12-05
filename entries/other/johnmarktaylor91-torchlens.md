---
name: "TorchLens"
genre: "other"
url: "https://github.com/johnmarktaylor91/torchlens"
repo: "johnmarktaylor91/torchlens"
license: "Apache-2.0"
stars: 714
language: "Python"
created: "2022-10-14"
updated: "2026-11-26"
forks: 35
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 187359
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120019124990472283"]
fetched_at: "2026-11-27T05:26:20.091570+00:00"
---

# TorchLens

> 出典の確認日時: 2026-11-27 05:25 UTC ～ 2026-11-27 05:26 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- PyTorchモデルに `tl.trace` を適用し、実行された演算とその結果を記録します。トレースから演算やモジュールを参照し、活性や勾配の選択・抽出、計算グラフの可視化、活性の編集と編集後の下流への影響の調査ができます。READMEには `tl.validate` による各ステップの再実行結果の検証も説明されています。

## 目的・背景

- READMEでは、任意のネットワークの中間活性を取り出したり編集したりする作業を、モデルごとに個別実装せずに行うためのツールとして説明されています。

## 依存関係

- READMEのバッジはPyTorch 2.1以降を示しています。

## 実行条件

- READMEの例では、PyTorchモデルと入力を用意し、`tl.trace(model, input)` を呼び出します。初回の全演算記録は通常のforward passより遅く、READMEはGPT-2で約2倍から小規模モデルで数十倍の時間がかかる場合があると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、モデルを評価モードにして `trace = tl.trace(model, input)` を実行します。演算は `trace["tanh_6"]`、モジュールは `trace["transformer.h.5.mlp"]` のように参照できます。可視化には `trace.draw()` を使います。

## 変更履歴

- 2026-12-05: 初回登録
