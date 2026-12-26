---
name: "Multi-Agent CAD (MAC)"
genre: "3d-motion"
url: "https://github.com/Pan-Chera/Multi-Agent-CAD"
repo: "Pan-Chera/Multi-Agent-CAD"
license: "MIT"
stars: 1127
language: "Python"
created: "2026-07-30"
updated: "2026-11-04"
forks: 108
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 15
size_kb: 2429
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークの数値は作者がREADMEで報告したもの。提示されたREADME本文はQuick Start途中で終わっているため、完全なインストール・実行手順や全依存条件はここでは確認できない。自然言語入力の対応言語も明記を確認できず不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136584218973245503"]
fetched_at: "2026-12-26T03:36:38.198309+00:00"
---

# Multi-Agent CAD (MAC)

## 出来ること

- 自然言語の設計 brief から編集可能な工学形状を生成するCADプロジェクト。単品の生成に加え、複数部品の分解・生成・組み立て・検証を行う実験的なアセンブリ生成を掲げる。READMEはSTEP、STL、GLB出力と、アセンブリのURDF出力を説明している。作者掲載の単品ベンチマークでは、10個のprompt・141 featureの評価でMAC v2が140/141 feature pass（99.3%）と報告されている。この数値はアセンブリの成功率ではない。

## 目的・背景

- 単品のText-to-CADワークフローを基礎に、視覚的検証、独立Judge、実験的な複数部品アセンブリ生成を加えたとREADMEに記載。生成結果は curated examples として提示され、アセンブリのprompt成功率を測定したものではないと明記されている。

## 依存関係

- READMEが明示する実行環境の要件はPython 3.11以上。build123dを利用すると記載されている。Quick Startにはconda環境定義ファイルの作成・有効化と、aider-chat==0のインストール行の冒頭があるが、提示された本文が途中で終わっているため、残りの依存関係や完全な手順は確認できない。

## 実行条件

- READMEのQuick Startはリポジトリをcloneし、environment.ymlからconda環境を作成して有効化する手順から始まる。README記載の環境要件はPython 3.11以上。APIキー等を含む完全な実行条件は、提示されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、公式リポジトリをcloneしてプロジェクトディレクトリへ移動し、`conda env create -f environment.yml`、`conda activate multi_agent_cad`を実行する。続く依存導入行は提示本文で途切れているため、完全な導入・起動手順は公式READMEで確認する。

## 変更履歴

- 2026-12-26: 初回登録
