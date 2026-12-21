---
name: "Poseidon's Kiss"
genre: "other"
url: "https://github.com/noclipepe/poseidons-kiss"
repo: "noclipepe/poseidons-kiss"
license: "unknown"
stars: 107
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 8
open_issues: 6
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 27548
archived: false
flags: ["unverified"]
risk_notes: "READMEは実物のトイレを使っておらず、投射物の経路も規定していると説明しています。ボウルの優位性はコミュニティレビューで投射物の動きにも依存すると指摘され、120組での差は p=0.093 と記載されています。結果はシミュレーション上の報告であり、実用上の効果は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/HeLi8866/status/2134656556885328331"]
fetched_at: "2026-12-21T03:42:45.625508+00:00"
---

# Poseidon's Kiss

## 出来ること

- トイレの水はねを2次元のFLIP/PIC系流体ソルバーでシミュレーションし、ボウル形状や水面上のトイレットペーパー配置を比較する研究コードとデータを公開しています。READMEでは、試した54形状のうち新設計48種を含む比較や、紙を1枚・2枚使う条件の比較を報告しています。

## 目的・背景

- 固体が水面に衝突した後に上向きの水柱が生じる現象（Worthington jet）を、トイレの水はねに当てはめて調べています。READMEは、ボウル形状の探索で高い水はねが17/120から8/120に減ったと報告しています（53%減、exact McNemar検定 p=0.093）。実物のトイレは使っていません。

## 依存関係

- README本文には依存パッケージの一覧がありません。方程式・定数・データ辞書は `docs/METHODS.md` にあると案内されていますが、その内容は今回の添付資料に含まれていません。

## 実行条件

- READMEによると、水は数千個のマーカーで表現され、6 mm格子上で各落下を1.5 ms間隔・340回計算します。投射物は直径32〜64 mmの円で、落下経路は規定され、水からの反作用は受けません。実行環境や必要なソフトウェアの条件は添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは再現手順を「Reproduce it」節とコード・データへのリンクに案内していますが、添付部分には具体的なコマンドや実行手順がありません。実行方法の詳細は未確認です。

## 変更履歴

- 2026-12-21: 初回登録
