---
name: "Ablagent"
genre: "agent-framework"
url: "https://github.com/Blackfrost-AI/Ablagent"
repo: "Blackfrost-AI/Ablagent"
stars: 121
forks: 37
open_issues: 1
size_kb: 15847
language: "Python"
created: "2026-11-24"
updated: "2026-11-28"
archived: false
license: "Apache-2.0"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Blackfrost_AI/status/2126519036741927244"]
fetched_at: "2026-11-28T17:39:34.112968+00:00"
---

# Ablagent

## 出来ること

- READMEによると、DWM Interchange Protocol v0に基づく実験計画、介入のコンパイル、成果物の検証を扱う。オフラインの合成ランタイムに加え、小規模な密なHugging Face safetensorsチェックポイントをCPUで処理する実行経路があり、intake、baseline、capture、rank-one bake、Hugging Face形式のexportを行う。検証ゲートはスキップとして記録され、実行結果はnot_eligibleとなる。量子化形式の研究資料もあるが、FP8、NVFP4、GGUF、IQ codecの直接編集は実装されていない。

## 目的・背景

- READMEでは、abliterationや拒否方向の研究を起点に、介入箇所・座標空間・writer・評価を明示して、拒否除去以外の学習済み挙動も調査するためのDomain Weight Modification研究フレームワークとして説明している。保存した重み編集を効果の証拠とみなさず、実験の前提と検証記録を明示する方針。

## 依存関係

- READMEの記載範囲では、実チェックポイント実行にHugging Face形式の小規模な密なsafetensorsモデルを使用する。対応範囲外の入力はfail closedとなる。

## 実行条件

- README記載の条件はPython 3.11以上、CPUのみ。QuickstartではGPUやモデルのダウンロードを必要としない。実チェックポイント経路は、利用者が指定する小規模な密モデルが対象。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、リポジトリをcloneしてルートディレクトリから実行する。READMEに掲載されたコマンドはmacOS/Linux shell向け。実チェックポイント処理ではHugging Faceリンクを指定し、intakeからexportまで進める。

## 変更履歴

- 2026-12-04: 初回登録
