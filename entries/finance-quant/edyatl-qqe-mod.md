---
name: "edyatl/qqe-mod"
genre: "finance-quant"
url: "https://github.com/edyatl/qqe-mod"
repo: "edyatl/qqe-mod"
license: "unknown"
stars: 8
language: "Jupyter Notebook"
created: "2023-03-05"
updated: "2023-03-05"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 45
archived: false
flags: ["unverified"]
risk_notes: "READMEはTA-Lib用Python wrapperの使用を記載しているが、インストール手順、対応環境、ライセンス条件、TradingView版との一致、実運用上の有効性はこの資料から確認できない。売買シグナルの効果は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_zheergen/status/2133728414993625426"]
fetched_at: "2026-12-24T22:05:42.740795+00:00"
---

# edyatl/qqe-mod

## 出来ること

- READMEに掲載されたQQE MODの説明では、RSIを平滑化して2組のQQE系列と適応型トレンドラインを計算し、RSI平滑値とボリンジャーバンドの条件を組み合わせて、条件一致時に青または赤のバーを表示する。READMEはPython portとTA-Lib用Python wrapperの利用を述べている。

## 目的・背景

- TradingView向けQQE MODのPython移植として、元インジケーターの計算ロジックをPythonで扱うためのリポジトリ。READMEは元のTradingViewスクリプトへのリンクを示している。

## 依存関係

- READMEにはTA-Lib用Python wrapper（Cythonベース）の使用が記載されている。

## 実行条件

- READMEから確認できるのはPython移植であることとTA-Lib用Python wrapperの使用まで。Python・TA-Libの対応版、OS、追加依存関係は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは具体的な導入・実行コマンドを記載していない。掲載されたPine Scriptの計算概要を参照できるが、Python版の実行方法はREADMEから確認できない。

## 変更履歴

- 2026-12-24: 初回登録
