---
name: "Aholo Viewer"
genre: "other"
url: "https://github.com/manycoretech/aholo-viewer"
repo: "manycoretech/aholo-viewer"
license: "MIT"
stars: 1181
forks: 123
open_issues: 0
size_kb: 97190
language: "C++"
created: "2026-05-12"
updated: "2026-12-10"
archived: false
commits_30d: 52
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
risk_notes: ""
sources: ["https://x.com/dextune/status/2121574114033058170"]
fetched_at: "2026-12-14T22:53:55.940043+00:00"
---

# Aholo Viewer

## 出来ること

- 公式READMEによると、3D Gaussian Splatting（3DGS）とMeshを描画するレンダラーです。巨大な3DGSを扱うためChunked Streaming LOD方式を使うと説明されています。アセット変換、ESZ chunk LOD、voxel colliderについては別のREADMEやマニュアルを参照するよう案内されていますが、各機能の具体的な仕様はこのREADMEでは確認できません。

## 目的・背景

- 3DGSとMeshの描画、および巨大な3DGSを扱うことを目的とするプロジェクトです。性能に関する説明は公式READMEの記載です。

## 依存関係

- リポジトリ全体のビルド要件としてNode.js >= 22.22.1とpnpm（corepack推奨）が記載されています。サブモジュールを含むため、READMEは `git clone --recurse-submodules https://github.com/manycoretech/aholo-viewer.git` での取得を案内しています。個別パッケージの依存条件は各パッケージ資料を参照してください。

## 実行条件

- 利用手順は公式マニュアルを参照するよう案内されています。READMEにはリポジトリルートで実行するコマンドとして `pnpm install`、`pnpm dev`、`pnpm check`、`pnpm build`、`pnpm preview` が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、サブモジュール込みでリポジトリを取得し、ルートで `pnpm install` の後に `pnpm dev` を実行します。利用方法の詳細はREADMEが案内する公式マニュアルを参照してください。

## 変更履歴

- 2026-12-14: 初回登録
