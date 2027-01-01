---
name: "CQ_Gears"
genre: "other"
url: "https://github.com/meadiode/cq_gears"
flags: ["low-quality", "unverified"]
risk_notes: "READMEに「Work in progress...」「Might be unstable, but somewhat usable.」と記載されています。 READMEでは開発中で不安定な場合があると記載されています。安定性や実用性は独立確認されていません。また、最新のCadQuery開発版が必要で、リリース版2.1では動作しないとされています。"
repo: "meadiode/cq_gears"
stars: 177
forks: 13
open_issues: 9
size_kb: 42494
language: "Python"
created: "2021-07-19"
updated: "2024-12-27"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138442010910474241"]
fetched_at: "2027-01-01T02:36:22.809536+00:00"
---

# CQ_Gears

## 出来ること

- CadQueryで、平歯車、はすば歯車、やまば歯車、内歯車、遊星歯車機構、直・はすばかさ歯車、ラックを生成できます。README記載の対応内容です。

## 目的・背景

- 歯車のインボリュート形状を生成するCadQueryベースのツールです。READMEでは、OpenSCAD向けGears Libraryに着想を得ており、数式の一部もそこから借用したと説明されています。

## 依存関係

- CadQuery環境が必要です。READMEによると、最新のCadQuery開発版が必要で、リリース版2.1は動作しません。numpyは未導入の場合に自動インストールされると記載されています。サンプルノートブックにはJupyterとjupyter-cadqueryが必要で、一部ではmatplotlibとipymplも使われます。

## 実行条件

- READMEにはOS別の条件は記載されていません。CadQuery環境と最新の開発版が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CadQuery環境を用意し、READMEの例のように`import cadquery as cq`と`from cq_gears import SpurGear`を読み込みます。`SpurGear(module=1.0, teeth_number=19, width=5.0, bore_d=5.0)`で歯車パラメータを作り、`cq.Workplane('XY').gear(spur_gear)`で形状を構築します。READMEでは、歯車クラスのインスタンス化だけではソリッドは作られず、`gear`または`addGear`に渡して構築すると説明されています。

## 変更履歴

- 2027-01-01: 初回登録
