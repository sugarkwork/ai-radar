---
name: "Parallax"
genre: "agent-framework"
url: "https://github.com/nickvasilescu/parallax"
repo: "nickvasilescu/parallax"
license: "MIT"
stars: 269
language: "TypeScript"
created: "2026-11-13"
updated: "2026-11-19"
forks: 186
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 16088
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとHermesエンジンはスタンドイン相手のエンドツーエンド試験のみで、実際のHermesエージェントでは未実行。投稿の「自分のHermesで動かせる」という紹介は、実機での動作確認済みを意味しない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2122177873049997543"]
fetched_at: "2026-12-20T19:14:53.945390+00:00"
---

# Parallax

## 出来ること

- 画像・動画・音声・音楽の各スタジオ、コミュニティフィード、ライブラリ、開発者API、エージェントチャットを備えるWebアプリ。エージェントチャットはスタンドイン、組み込みエージェント、Hermesエージェントの各エンジンに対応する。Hermesエンジンでは、ParallaxがMCP経由でスタジオのツールをエージェントに提供し、画像生成時に利用者へ価格付きの承認カードを表示するとREADMEにある。

## 目的・背景

- 作者は、画像・動画・音声制作とエージェントチャットを一つのWebアプリにまとめたオープンソースの実験的プロジェクトとして説明している。READMEには独立・非公式・実験的なプロジェクトとの注意書きがある。

## 依存関係

- README記載の起動条件はNode.js 22.13以降。データベースにはSQLiteを使用する。実生成にはtreg.toのゲートウェイとTREG_TOKENが必要。Hermesエンジン利用にはHermesエージェントなどの設定が必要で、詳細はREADMEが案内するdocs/hermes-on-orgo.mdに記載されている。

## 実行条件

- モデル提供者のキーを設定しない場合はモックモードとなり、組み込みサンプルファイルで画面を試せる。実生成では.env.localにTREG_TOKENを設定する。READMEは実生成モデルの価格を生成前に表示すると説明している。公開サーバーに置く前にSECURITY.mdを読むよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、リポジトリをcloneしてディレクトリへ移動し、npm ciを実行後、PARALLAX_DEMO_SEED=1 npm run devで起動する。READMEの記載ではNode.js 22.13以降が必要。モデルキーなしでもサンプルファイルで試せる。

## 変更履歴

- 2026-12-20: 初回登録
