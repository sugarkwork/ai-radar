---
name: "splat-walkthrough"
genre: "3d-motion"
url: "https://github.com/michaelrubloff/splat-walkthrough"
repo: "michaelrubloff/splat-walkthrough"
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録です。個別環境での実用性・再現性は確認していません。"
stars: 175
forks: 22
open_issues: 0
size_kb: 41957
language: "TypeScript"
created: "2026-12-03"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:12:51.623600+00:00"
---

# splat-walkthrough

## 出来ること

- Gaussian splatの場所スキャン（.ply）から、歩行者がスマートフォンを持って歩くような動画を作るAIコーディングエージェント向けスキル。READMEでは、カメラのフォーカスや被写界深度、音声、画面比率、エフェクト、スキャン内のグラフィックスを扱えると説明されています。これらはREADMEの説明であり、個別環境での動作を独立に確認したものではありません。

## 目的・背景

- READMEによると、撮影済み動画ではなくGaussian splatスキャンをレンダリングして、場所を歩いて見せる動画を制作します。初回は短い動画を作り、プレビューへのフィードバックを繰り返して調整する手順が案内されています。

## 依存関係

- README記載の前提は、場所のGaussian splatスキャン（.ply。サンプルスキャンも利用可能）、グラフィックス性能のあるコンピューター、コマンド実行と画像確認ができるAIコーディングエージェントです。WindowsとmacOS向けのインストール手順が案内されています。

## 実行条件

- READMEは、WindowsではNVIDIA GPU搭載PCを想定し、macOSでは16 GBのApple Siliconノートで3エンジンの640×360ウォークスルー・ポータル・エフェクトテストが通ったと記載しています。テスト範囲や個別環境での再現性は別途確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：AIアシスタントに「Set up the splat walkthrough skill from https://github.com/michaelrubloff/splat-walkthrough. Follow INSTALL-mac.md on a Mac or INSTALL-windows.md on Windows, then tell me the verdict.」と依頼します。セットアップ後、スキャンのあるフォルダーでアシスタントを開き、場所や動画の用途を伝えてウォークスルーを依頼します。質問に答え、無音プレビューと音声のプレビューにフィードバックし、承認後に最終動画を生成します。

## 変更履歴

- 2026-12-21: 初回登録
