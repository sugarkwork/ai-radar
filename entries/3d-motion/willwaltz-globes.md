---
name: "Globes"
genre: "3d-motion"
url: "https://github.com/willwaltz/globes"
repo: "willwaltz/globes"
license: "MIT"
language: "TypeScript"
updated: "2026-10-20"
open_issues: 1
commit_cadence: "stale"
size_kb: 683
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・描画効果は作者の説明であり、独立した実測ではない。"
stars: 73
forks: 11
created: "2026-10-20"
commits_30d: 0
commits_90d: 2
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120214914526515385"]
fetched_at: "2026-11-30T03:42:22.269890+00:00"
---

# Globes

## 出来ること

- WebGPUとthree.jsを使って、水の揺れや飛沫、泡、ガラス面の水滴などを含むガラス球をリアルタイムにシミュレーションして描画する。球を傾けたり振ったりでき、砂地、鯉、海藻、イソギンチャク礁、海泡などの球を切り替えられる。READMEによれば水の描画は屈折や砂地の集光模様を含む。

## 目的・背景

- 水の入ったガラス球の動きと見た目をGPUでシミュレーションするプロジェクト。設計や性能面の経緯はREADMEが案内する docs/architecture.md に記録されている。

## 依存関係

- README記載の主要技術はthree.js（WebGPU renderer）、Vite、Electron。ビルドと実行にはNode.js 22.12以降が必要。

## 実行条件

- WebGPU対応環境と高速なGPUが必要。READMEではChromium系ブラウザーとElectronで開発し、他のブラウザーは未検証と説明している。LinuxではWebGPUを設定するElectronアプリが利用しやすいとされる。デスクトップ球はGNOMEの壁紙設定を読む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.12以降を用意し、リポジトリで `npm install` の後、Electronアプリを起動するには `npm run dev`、Web版の開発サーバーを起動するには `npm run web` を実行する。Web版は表示されたアドレスをWebGPU対応ブラウザーで開く。

## 変更履歴

- 2026-12-04: 初回登録
