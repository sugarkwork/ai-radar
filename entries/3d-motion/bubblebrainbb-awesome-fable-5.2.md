---
name: "Awesome Fable 5.2"
genre: "3d-motion"
url: "https://github.com/BubbleBrainBB/awesome-fable-5.2"
flags: ["unverified"]
risk_notes: "ライセンスは不明。ナレーションに外部サービスを使う作品がある。 GitHub APIでライセンスを確認できていません。"
repo: "BubbleBrainBB/awesome-fable-5.2"
stars: 155
forks: 24
open_issues: 0
size_kb: 29715
language: "C++"
created: "2026-11-15"
updated: "2026-11-22"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_algoit/status/2122861237503754324"]
fetched_at: "2026-12-23T09:21:12.428402+00:00"
---

# Awesome Fable 5.2

## 出来ること

- Metal compute shaderを用いた潜水、猫視点の庭、登山、蜂の観察、鳥の飛行などの映像作品を収録。作者によると、Claude Codeで作成したコードで映像と音を計算し、一部作品のナレーションには外部音声合成を使用した。完成映像はGitHub Releasesから参照できる。

## 目的・背景

- 写真や既製の3Dモデル、汎用レンダラーを使わない映像制作の実例。READMEは作品ごとのレイマーチング、パストレーシング、地形生成、音響合成の構成を説明している。

## 依存関係

- 映像作品の要件としてclang++、Python 3、numpy、scipy、Pillow、ffmpegを記載。登山と蜂の作品のナレーションにはネットワーク接続が必要。

## 実行条件

- README記載の映像レンダリング環境はApple Silicon搭載Mac、macOS、Metal。Spring Awakeningの音声版にはedge-ttsとSeed Audioを使用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリの作品一覧から対象作品を選び、各作品のREADMEで詳細と既知の制約を確認する。完成映像を見る場合は対応するReleasesのMP4を参照する。自分でレンダリングする場合は作品別の依存関係を用意する。添付READMEの取得範囲には具体的な実行コマンドの記載がない。

## 変更履歴

- 2026-12-23: 初回登録
