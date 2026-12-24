---
name: "Dioramas"
genre: "3d-motion"
url: "https://github.com/blendi-remade/dioramas"
repo: "blendi-remade/dioramas"
license: "MIT"
stars: 1014
language: "JavaScript"
created: "2026-09-30"
updated: "2026-09-30"
forks: 103
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 306620
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133899579523481820"]
fetched_at: "2026-12-24T06:30:24.517808+00:00"
---

# Dioramas

## 出来ること

- 3Dシーンを主役にしたインタラクティブなランディングページを構築するフレームワーク。READMEでは、three.jsベースのエンジンにHDRポスト処理、ボリュメトリックスポットライト、平面反射、手続き型テクスチャ、スクロール演出などを備えると説明。20件の作例が同梱され、各作例には操作要素がある。

## 目的・背景

- AI生成のヒーローアセットと3Dエンジンを組み合わせ、シーンそのものをページとして見せるウェブサイト制作を目的とする。READMEによると、作例は1ページのブリーフをもとにAIコーディングエージェントで制作し、スクリーンショット確認とレビューを反復した。

## 依存関係

- README記載のアセット生成手順ではfal上のNano Banana 2とMeshy 7.1を使い、FAL_KEYが必要。生成を行わずリポジトリを実行する手順ではnpm installを実行する。第三者ライブラリは個別ライセンスとREADMEに記載。

## 実行条件

- README記載の起動手順はリポジトリをcloneし、npm install後にnpm run devを実行。モデルはリポジトリに含まれる。READMEはデスクトップGPUを推奨し、全体を60 fps向けに調整したと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてnpm installを実行し、npm run devでギャラリーを起動する。独自アセットを生成する場合は.env.exampleを.envへコピーしてFAL_KEYを設定し、node scripts/gen.mjs all assets/jobs/<your-job>.json、続けてnode scripts/optimize-all.mjsを実行する。

## 変更履歴

- 2026-12-24: 初回登録
