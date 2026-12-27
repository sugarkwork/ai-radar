---
name: "Bottle Sea"
genre: "3d-motion"
url: "https://github.com/StarKnightt/bottle-sea"
repo: "StarKnightt/bottle-sea"
license: "MIT"
stars: 36
language: "HTML"
created: "2026-12-10"
updated: "2026-12-22"
forks: 10
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 370725
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131667873999585696"]
fetched_at: "2026-12-27T10:57:27.036814+00:00"
---

# Bottle Sea

## 出来ること

- three.jsとWebGPUで構築された、ブラウザー上で操作できる海と島の飛行シーン。約83秒の映像を再生し、終了後にドローンを操作して瓶の中の海から室内へ引き戻る体験ができるとREADMEは説明しています。水、岩、森林、村、船、鳥、雲、ガラス、室内、音をコードで生成すると記載されています。

## 目的・背景

- READMEによると、瓶の中に海がある景観をワンカットの飛行映像として表現する作品です。画像テクスチャ、3Dモデル、音声録音は使用していないと作者は説明しています。

## 依存関係

- READMEではthree.jsを使い、WebGPU向けに構築したと説明されています。ローカル開発にはpnpmを使う手順が記載されています。

## 実行条件

- READMEの案内では、WebGPUが必要で、現行のChromeまたはEdgeを使用します。WebGPU非対応ブラウザーには録画映像を表示するとあります。作者はChromiumとRTX 4060で構築・テストしたと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/StarKnightt/bottle-sea.git`、`cd bottle-sea`、`pnpm install`、`pnpm dev`。ビルドは`pnpm build`で、`index.html`を再生成します。既存の`index.html`をChromeまたはEdgeで開く方法も記載されています。

## 変更履歴

- 2026-12-27: 初回登録
