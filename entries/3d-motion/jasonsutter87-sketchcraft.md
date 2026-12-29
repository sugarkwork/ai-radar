---
name: "SketchCraft"
genre: "3d-motion"
url: "https://github.com/jasonsutter87/sketchcraft"
repo: "jasonsutter87/sketchcraft"
stars: 375
forks: 48
open_issues: 17
size_kb: 148733
language: "Rust"
created: "2026-11-13"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125741574315442474"]
fetched_at: "2026-12-29T09:30:18.035388+00:00"
---

# SketchCraft

## 出来ること

- 輪郭を描いて押し出し、部屋や家具などを3Dで設計できる。READMEによると、SketchUpファイルの読み込み、木工用のカットリストや切断計画、Blender向けのFBX・glTF出力に対応する。MCPではモデル操作、レンダリング画像の取得、情報取得をエージェントから利用できる。これらはREADMEに記載された機能で、実機での動作は未検証。

## 目的・背景

- 住宅や家具などを設計するためのオープンソース3Dモデラー。作者は無料で使え、アカウントやサブスクリプション、透かし、有料アップグレードがないと説明している。通常のモデリングはオフラインで利用でき、更新確認や利用者が要求した地図画像の取得には通信する。

## 依存関係

- READMEではRustエンジンとReact・three.jsのインターフェースを備えたTauriアプリと説明している。DWGとIFCの読み込みには、それぞれ無料の補助ツールが必要とされる。

## 実行条件

- READMEの配布案内はMac、Windows、Linux向け。Windowsは10・11のx64と11のARM64、Linuxはx64とARM64を案内している。Mac・Windows版は署名されていないため、初回起動時にOSから確認を求められる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリの「Get the latest version」からOSに合う版を選ぶ。起動後、画面右上の「Learn」で手順付きレッスンを開ける。作例を見る場合は「Library › Examples › Townhouse」を開く。CLIを使う場合はリリース内の対応プラットフォーム用CLIを入手し、README記載の `sketchcraft mcp --doc model.sketchcraft` でMCPサーバーを起動する。

## 変更履歴

- 2026-12-29: 初回登録
