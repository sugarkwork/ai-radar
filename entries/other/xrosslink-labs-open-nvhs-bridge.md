---
name: "Open NVHS Bridge"
genre: "other"
url: "https://github.com/xrosslink-labs/Open-NVHS-Bridge"
repo: "xrosslink-labs/Open-NVHS-Bridge"
license: "CERN-OHL-S-2.0"
stars: 198
language: "unknown"
created: "2026-12-10"
updated: "2026-12-26"
forks: 23
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 13163
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADMEに記載されたシミュレーション結果で、独立した実機測定としては確認していない。RTX 3090、RTX A5000、RTX A6000への対応はREADMEでも理論上としている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2132042886166487363"]
fetched_at: "2026-12-27T02:16:27.848574+00:00"
---

# Open NVHS Bridge

## 出来ること

- A100 PCIe向けの2スロットNVLink 3.0ブリッジを自作するための設計ファイルを提供。READMEにはEasyEDA Proプロジェクト、回路図PDF、Gerber、BOM、実装用データ、STEPモデルが挙げられている。A100ではブリッジ1個あたり片方向100 GB/s、3個でカード間片方向600 GB/sとしている。性能表は50 Gb/s NRZでのシミュレーション値。

## 目的・背景

- 作者は、A100 PCIe用NVLinkブリッジが入手しにくく高価なことを背景に設計したと説明。READMEによると、初期の4層基板は25 Gb/sではリンクしたが50 Gb/sでは動作せず、その後設計をやり直したという。これらは作者の記述で、独立した検証結果ではない。

## 依存関係

- READMEに記載された設計・製造資料はEasyEDA Proプロジェクト、回路図PDF、Gerber、BOM、pick-and-placeファイル、STEPモデル。製造前にfab/FABRICATION.mdを読むよう案内されている。

## 実行条件

- ソフトウェアの実行ではなく、基板の製造・組み立てが必要。READMEはA100 PCIe向けとし、基板を6層、厚さ1.2 mmと記載。50 Gb/sでの設計では指定スタックアップとビア工程が重要で、製造業者の既定設定では設計条件が崩れる可能性があるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのfab/から製造データとBOM等を確認し、製造を依頼する前にfab/FABRICATION.mdの指定条件を確認する。組み立て済み品の販売案内もREADMEにある。

## 変更履歴

- 2026-12-27: 初回登録
