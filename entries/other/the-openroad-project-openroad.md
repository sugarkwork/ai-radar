---
name: "OpenROAD"
genre: "other"
url: "https://github.com/The-OpenROAD-Project/OpenROAD"
repo: "The-OpenROAD-Project/OpenROAD"
license: "BSD-3-Clause"
stars: 3459
language: "Verilog"
created: "2019-10-28"
updated: "2027-01-01"
forks: 1154
open_issues: 308
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1069555
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139007588524269746"]
fetched_at: "2027-01-01T20:38:34.019632+00:00"
---

# OpenROAD

## 出来ること

- デジタル半導体の物理設計を支援するオープンソースの基盤アプリケーション。READMEは、フロアプラン、配置、クロックツリー合成、配線、仕上げまでの設計工程を説明している。

## 目的・背景

- IC設計のコストや期間に関する障壁を下げ、柔軟なフロー制御を可能にすることを目的としている。READMEによると、TclおよびPythonのバインディングを持つAPIを通じてフローを制御できる。

## 依存関係

- READMEに記載された設計フローの入力はRTL、SDC、.lib、.lef。フロー例では論理合成にYosys、GDSII生成とDRC/LVSチェックにKLayoutを使用する。これらがOpenROAD単体の必須依存関係であるとはREADMEから確認できない。

## 実行条件

- READMEには対応OSや実行環境の具体的な要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の主な設計工程は、フロアプラン初期化、配置、クロックツリー合成、セットアップ／ホールド最適化、グローバル配線、詳細配線、チップ仕上げ。すぐに利用できるプロトタイピングおよびテープアウト用フローとしてOpenROAD-flow-scriptsが案内されている。

## 変更履歴

- 2027-01-01: 初回登録
