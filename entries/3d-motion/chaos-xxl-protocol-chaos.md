---
name: "OpenWorld / Protocol Chaos"
genre: "3d-motion"
url: "https://github.com/chaos-xxl/protocol-chaos"
repo: "chaos-xxl/protocol-chaos"
license: "Apache-2.0"
stars: 28
language: "JavaScript"
created: "2026-12-08"
updated: "2026-12-22"
forks: 1
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 79510
archived: false
flags: ["unverified"]
risk_notes: "投稿は「自分のリポジトリの情報」を使うと説明しているが、READMEの手順ではProtocol Chaos内の記録を選択する。READMEでは「procedural triangles」「モデルや画像テクスチャを使わない」という実装詳細を確認できないため、これらは未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132422850485080311"]
fetched_at: "2026-12-26T17:34:16.284916+00:00"
---

# OpenWorld / Protocol Chaos

## 出来ること

- 選択したProtocol Chaosの記録をもとに、ローカルでオフラインのWebページとして3Dシーンを生成する。READMEによると、アシスタントが記録をグループ化して場所や物体を特定し、最大のグループが地形、ほかの2グループが詳細に反映される。three.jsでシーンを描画する。記録の検索、表示の変更、マーカーの表示切替、シーン画像の保存も案内されている。

## 目的・背景

- READMEは、会話に散らばった計画や決定などの記録を、関連する物体をたどって見つけられるようにする用途を説明している。Protocol Chaosは複数のAIアシスタントで記録を共有するためのメモリプロトコルとして紹介されている。

## 依存関係

- READMEに記載された自分用OpenWorldの手順では、macOSまたはLinuxとNode.js 20以降を使用する。

## 実行条件

- READMEの案内では、Protocol Chaos内で対象の記録を選び、アシスタントにシーンを生成させてローカルのページを開く。初回はセットアップとインポート設定を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. macOSまたはLinuxでNode.js 20以降を用意する。
2. README記載のOpenWorldスキル手順をAIアシスタントに読み込ませ、セットアップとインポートの選択肢を確認する。
3. 取り込む記録を選び、生成されたローカルページを開く。

READMEは初回にセットアップとインポート内容を確認するよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
