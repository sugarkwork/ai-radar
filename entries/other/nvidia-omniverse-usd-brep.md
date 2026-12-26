---
name: "USD BRep"
genre: "other"
url: "https://github.com/NVIDIA-Omniverse/usd-brep"
repo: "NVIDIA-Omniverse/usd-brep"
license: "Apache-2.0"
stars: 2239
language: "C++"
created: "2026-10-08"
updated: "2026-12-19"
forks: 342
open_issues: 42
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 25891
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132969450462949799"]
fetched_at: "2026-12-26T07:28:24.075667+00:00"
---

# USD BRep

## 出来ること

- OpenUSD上でBRepソリッドを作成・編集し、`PrelimBrep` primとして読み書きできます。READMEにはブーリアン演算、フィレット、スイープ、オフセット、形状・トポロジー欠陥の修復、三角形メッシュへのテセレーション、OpenCASCADEとの変換が挙げられています。C++とPython APIを提供し、USDファイル内のBRepを`UsdGeomMesh`として書き出すテセレータも含みます。

## 目的・背景

- OpenUSDで境界表現（BRep）ソリッドを保持・編集するためのリポジトリです。READMEによると、BRepのトポロジーとNURBSまたは解析幾何をUSDに保存する`PrelimBrep` primのスキーマや、検証・修復・表示・変換のツールを含みます。

## 依存関係

- READMEにはOpenUSD、SMLibカーネル、OpenCASCADEとの変換機能が記載されています。個別機能の依存関係やビルド時の全依存一覧は、このREADMEだけでは特定できません。

## 実行条件

- README記載のPythonパッケージはCPython 3.12向けで、Linux（x86_64、aarch64）およびWindowsに対応します。インストール例は`pip install usd-brep`です。ソースからのビルド要件はREADMEが案内する`BUILDING.md`を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install usd-brep`後に`usd_brep`を読み込み、球と箱を作成してブーリアン差分を実行し、`usd_brep.usd.export_brep(cut, "cut.usda")`でUSDへ書き出します。既存シーンの修復例は`usd_brep.usd.heal_file("input.usdc", "input_healed.usdc")`です。

## 変更履歴

- 2026-12-26: 初回登録
