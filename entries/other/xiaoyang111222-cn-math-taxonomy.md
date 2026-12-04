---
name: "中小学・高中多学科知识图谱与题库"
genre: "other"
url: "https://github.com/xiaoyang111222/cn-math-taxonomy"
repo: "xiaoyang111222/cn-math-taxonomy"
license: "unknown"
language: "Python"
created: "2026-10-18"
updated: "2026-12-04"
forks: 2689
open_issues: 21
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 61904
archived: false
flags: ["unverified"]
risk_notes: "READMEによれば、先修関係や習熟基準、診断問題の答えは教師による確認が必要。高校数学・英語の問題は盲解による再確認がなく、verifyと答えは同じ式に由来する。教育・診断・学習経路の推奨に使う際は、この制約を考慮すること。商用利用は別途許諾が必要。 GitHub APIでライセンスを確認できていません。"
stars: 9960
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120669402441912539"]
fetched_at: "2026-12-04T17:26:10.114038+00:00"
---

# 中小学・高中多学科知识图谱与题库

## 出来ること

- READMEでは11教科にわたる4,234の知識点、6,671の先修関係、17,104問を収録すると説明している。数学データは `data/topics.json`、先修関係は `data/dependencies.json`、教科別問題は `data/questions/<教科>.json` にある。Python例では、対象知識点の先修IDを取得して名称を表示する。README記載のオンライン診断デモでは、配方法の診断から先修知識をたどる例を試せる。

## 目的・背景

- 各教科の知識を課程基準や教材範囲に沿って整理し、知識間の先修関係と問題データを提供することを目的としている。READMEは、先修関係や問題の品質には教師の確認が必要と明記している。

## 依存関係

- READMEで確認できる実行依存関係の記載はない。

## 実行条件

- リポジトリは2026-11-25以降、データとデータ生成・検証ツールを中心とし、ウェブサイトのソースコードは非公開リポジトリへ移管されたとREADMEに記載。データを使う例にはPythonとJSON読み込みを使用する。

対応言語: 対応する自然言語として、中国語（簡体字）の教科データをREADMEで確認。別の利用言語はREADMEの記載から確認できない。（出典: https://github.com/xiaoyang111222/cn-math-taxonomy）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデータ快速開始例に従い、リポジトリの `data/topics.json` と `data/dependencies.json` をPythonで読み込み、知識点IDに対応する先修知識点を取得する。問題データは `data/questions/` に教科別で格納されている。オンライン診断はREADME記載のデモURLから利用できる。

## 変更履歴

- 2026-12-04: 初回登録
