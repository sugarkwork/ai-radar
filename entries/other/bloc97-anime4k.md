---
name: "Anime4K"
genre: "other"
url: "https://github.com/bloc97/Anime4K"
repo: "bloc97/Anime4K"
license: "MIT"
stars: 21805
language: "Jupyter Notebook"
created: "2019-08-13"
updated: "2024-08-17"
forks: 1411
open_issues: 126
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 824086
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「マンガもAI」と述べる一方、公式READMEが説明する対象はアニメ映像のリアルタイム拡大・ノイズ除去であり、マンガ画像処理の機能はこのREADMEでは確認できない。 投稿の「マンガ」とREADMEが説明する「アニメ映像の拡大・ノイズ除去」は対象が一致するとは確認できない。READMEはネイティブ1080pのH.264・H.265・VC-1アニメ向けに最適化と説明し、低解像度や古い作品向けではないとしている。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:29:36.409646+00:00"
---

# Anime4K

## 出来ること

- 公式READMEによると、Anime4Kはアニメ映像向けのリアルタイム拡大・ノイズ除去アルゴリズム群。READMEは、ネイティブ1080pのH.264、H.265、VC-1でエンコードされたアニメ向けに最適化され、4K画面でのリアルタイム拡大を目的としていると説明する。画質に関する評価はREADME上の説明であり、独立した実測結果ではない。

## 目的・背景

- READMEは、再エンコードによる拡大を避け、再生時にリアルタイム処理する考え方を説明している。また、低解像度や劣化の大きい素材ではSRGAN系がより適する場合があるとしている。

## 依存関係

- READMEはGLSL対応のmpv、Plex、IINA向け導入資料を案内している。各プレーヤーの具体的なバージョンや追加依存条件は、添付READMEだけでは確認できない。

## 実行条件

- READMEではWindows、Linux、Mac向けに、GLSLとmpv、PlexまたはIINAを使う導入資料を案内している。処理対象として最適化されているのはネイティブ1080pのH.264、H.265、VC-1アニメ。720p以下や古い作品は最適化対象ではないと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのInstallation Instructionsから、利用OSとプレーヤーに対応する手順を選ぶ。READMEが案内する組み合わせは、WindowsはGLSL/mpvまたはGLSL/Plex、LinuxはGLSL/mpvまたはGLSL/Plex、MacはGLSL/mpv、GLSL/IINAまたはGLSL/Plex。詳細手順本文は添付READMEに含まれていない。

## 変更履歴

- 2026-12-20: 初回登録
