---
name: "softbodies"
genre: "3d-motion"
url: "https://github.com/holtsetio/softbodies"
repo: "holtsetio/softbodies"
license: "MIT"
stars: 126
language: "JavaScript"
created: "2025-01-21"
updated: "2025-06-16"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9207
archived: false
flags: ["unverified"]
risk_notes: "投稿者による体積補正の改造と測定値は、このREADMEでは確認できていない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/nagi_aiwatch/status/2138225879490912367"]
fetched_at: "2026-12-30T17:47:32.341365+00:00"
---

# softbodies

## 出来ること

- READMEによると、three.jsのWebGPURendererを使い、衝突を扱う軟体シミュレーションをブラウザー上でリアルタイムに実行する。

## 目的・背景

- READMEは、WebGL実装のTetSimを基に、three.js TSLで再実装し衝突検出を追加したと説明している。投稿者は既存コードを改造した球の押しつぶし実験を報告しているが、体積補正の実装や測定値はREADMEから確認できない。

## 依存関係

- READMEに記載された起動方法は `npm install` の後に `npm run dev`。個別の依存パッケージやバージョンはREADMEに記載されていない。

## 実行条件

- READMEの説明では、WebGPUを使うブラウザー内の実時間シミュレーション。対応ブラウザーや必要なGPU・OSの条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載の手順で `npm install`、続けて `npm run dev` を実行する。

## 変更履歴

- 2026-12-30: 初回登録
