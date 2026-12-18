---
name: "Manifold"
genre: "3d-motion"
url: "https://github.com/elalish/manifold"
repo: "elalish/manifold"
license: "Apache-2.0"
stars: 2509
language: "C++"
created: "2019-02-27"
updated: "2026-12-18"
forks: 313
open_issues: 48
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 133921
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/0xclayo/status/2121916191987929594"]
fetched_at: "2026-12-18T18:16:22.314837+00:00"
---

# Manifold

## 出来ること

- 公式READMEによると、Manifoldはmanifold triangle mesh（立体を表すメッシュ）の作成・操作を行う幾何ライブラリ。メッシュのBoolean演算、任意の頂点プロパティ、マテリアルのマッピング、メッシュの細分化・平滑化機能を提供すると説明されている。READMEは製造、CAD、構造解析、レンダリングを用途として挙げている。

## 目的・背景

- 作者は、信頼性を主目的として、例外的なケースを含めてmanifoldな出力を保証することを目指し、性能を副次的な目標としていると説明している。これはREADMEに記載されたプロジェクトの目標であり、独立した性能評価ではない。

## 依存関係

- READMEでは、並列化にTBBを利用すると説明されている（有効にした場合）。依存関係や有効化方法の詳細は、添付READMEの範囲では確認できない。

## 実行条件

- READMEにはC++、TS/JS、Pythonなど複数言語のバインディングとパッケージが記載されている。ManifoldCAD.orgではJS/TSのスクリプト環境とWASM版ライブラリを使い、Python向けにはmanifold3dとtrimeshの連携例が案内されている。個別環境の要件は添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、Pythonの場合はColabノートブックのコピーを作成し、manifold3dとtrimeshの連携例を使う方法を案内している。JS/TSの場合はManifoldCAD.orgのサンドボックスを案内している。READMEに記載された案内であり、実行確認はしていない。

## 変更履歴

- 2026-12-18: 初回登録
