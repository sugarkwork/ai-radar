---
name: "Voxelize"
genre: "other"
url: "https://github.com/voxelize/voxelize"
repo: "voxelize/voxelize"
license: "MIT"
stars: 705
language: "TypeScript"
created: "2022-02-03"
updated: "2026-12-15"
forks: 114
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 161982
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/dextune/status/2121604072897724832"]
fetched_at: "2026-12-15T15:59:07.342447+00:00"
---

# Voxelize

## 出来ること

- 現代的なブラウザーで動くマルチプレイヤー・ボクセルエンジン。公式READMEによると、サーバー側でチャンク生成・物理・エンティティ・イベントを扱い、クライアント側でThree.jsにより描画する。任意形状・サイズ・材質のブロックや独自エンティティ、複数ワールドを扱える。ヘッドレスエージェントと、ワールドに参加せず空撮するviewerも提供される。

## 目的・背景

- ブラウザー上で永続的なマルチプレイヤー・ボクセルワールドを構築するためのエンジン。READMEはTownをVoxelize上の稼働中のマルチプレイヤー世界として紹介している。

## 依存関係

- Quick Startの前提条件はRust、Node.js、pnpm、cargo-watch、wasm-pack、protoc。

## 実行条件

- README記載のQuick Startでは、前提ツールを用意してリポジトリをcloneし、依存関係・protocol buffers・WASM mesherと全パッケージを順に構築してdemoを起動する。READMEは現代的なブラウザーでの利用を説明しているが、具体的なOSやバージョン条件は記載していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：`git clone https://github.com/voxelize/voxelize.git`、`cd voxelize`、`pnpm install`、`pnpm proto`、`pnpm build`、`pnpm demo`。事前にRust、Node.js、pnpm、cargo-watch、wasm-pack、protocが必要。

## 変更履歴

- 2026-12-15: 初回登録
