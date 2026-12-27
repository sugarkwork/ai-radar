---
name: "PureCutCNC"
genre: "other"
url: "https://github.com/PureCutCNC/purecutcnc"
repo: "PureCutCNC/purecutcnc"
license: "Apache-2.0"
language: "TypeScript"
created: "2026-03-26"
updated: "2026-12-26"
forks: 17
open_issues: 89
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 44627
archived: false
flags: ["unverified"]
risk_notes: "READMEでは開発中とされ、シミュレーションは加工の安全を保証しないと明記されている。実機での動作や再現性は未確認。"
stars: 139
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2132093392163360916"]
fetched_at: "2026-12-26T23:55:13.387371+00:00"
---

# PureCutCNC

## 出来ること

- ブラウザー上で2.5D CAD/CAMの作業を行う。形状の作成、SVG・DXFの取り込み、STL・OBJ・STEPモデルを使った3D表面加工に対応するとREADMEに記載されている。ポケット、輪郭加工、V-carve、穴あけ、3D表面の粗加工・仕上げ加工などを設定し、2D・3D表示やシミュレーションでツールパスを確認してから出力できる。

## 目的・背景

- 形状作成・取り込みから加工操作の設定、ツールパスの確認、出力までを一つのワークスペースで行うことを目的としている。READMEでは、プロジェクトは開発中で、フォントやDXF対応、ツールパス最適化、シミュレーションなどを継続して改善中としている。

## 依存関係

- READMEのビルド・実行手順ではNode.js 20以降を推奨し、npmを使用する。

## 実行条件

- 依存関係をインストールして開発サーバーを起動する手順は `npm install`、`npm run dev`。本番ビルドは `npm run build`、ビルド済み成果物のローカルプレビューは `npm run preview`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 新規プロジェクトを作り、材料（stock）を設定する。2. 形状を描くかSVG/DXFを取り込む。3. 形状を編集・整理する。4. 対象形状にCAM操作を追加し、工具や加工パラメーターを設定する。5. Sketch、3D View、Simulationでツールパスを確認する。6. 確認後に出力する。READMEはシミュレーションを安全保証とはしておらず、機械・材料固定・工具・制御設定などの確認責任は操作者にあるとしている。

## 変更履歴

- 2026-12-27: 初回登録
