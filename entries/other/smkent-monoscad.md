---
name: "monoscad"
genre: "other"
url: "https://github.com/smkent/monoscad"
repo: "smkent/monoscad"
flags: ["unverified"]
risk_notes: "モデルごとにライセンスが異なる。利用前に各モデルのREADMEまたはLICENSEを確認すること。"
stars: 247
forks: 30
open_issues: 19
size_kb: 221212
language: "OpenSCAD"
created: "2023-10-07"
updated: "2026-12-18"
archived: false
license: "CC-BY-4.0"
commits_30d: 2
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135280724207116414"]
fetched_at: "2026-12-22T13:29:40.331910+00:00"
---

# monoscad

## 出来ること

- Gridfinityの収納箱、蓋付きビン、モジュラーホース、ドリルビット用クリップなどのOpenSCADモデルを参照できる。READMEによると、各モデルにはCLIでレンダリングする設定があり、Printables向けSTLも同じ方法で生成される。

## 目的・背景

- 作者のOpenSCADモデルとリミックスを一つのリポジトリで管理する。プリント用モデルはPrintablesにも公開されている。

## 依存関係

- mise、OpenSCAD CLI、SConsを利用する。第三者ライブラリはGitサブモジュールとして提供される。

## 実行条件

- READMEではmiseによるセットアップを案内している。OSや各ツールの最低バージョンは添付READMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. miseを用意してリポジトリをクローンする。
2. リポジトリ直下で `mise install` を実行する。
3. 対象モデルのディレクトリに移動して `scons -u` を実行する。
4. モデルディレクトリ内の `build` を確認する。

## 変更履歴

- 2026-12-22: 初回登録
