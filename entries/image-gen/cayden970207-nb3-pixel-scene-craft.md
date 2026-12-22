---
name: "Nano Banana 3 Pixel Scene Craft"
genre: "image-gen"
url: "https://github.com/cayden970207/nb3-pixel-scene-craft"
repo: "cayden970207/nb3-pixel-scene-craft"
license: "unknown"
stars: 237
language: "Python"
created: "2026-12-17"
updated: "2026-12-19"
forks: 23
open_issues: 2
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 29910
archived: false
flags: ["unverified"]
risk_notes: "ライセンス条件は取得資料では不明。無料Web版の利用条件と画像生成費用の詳細は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134891626573033558"]
fetched_at: "2026-12-21T07:21:03.865670+00:00"
---

# Nano Banana 3 Pixel Scene Craft

## 出来ること

- 等角投影の灰盒や2D構図を基に、タイル単位の画像生成、継ぎ目の処理、家具レイヤーの抽出を進める制作支援スキル。作者は深度マップ、歩行可能領域、前景オーバーレイを使う場面制作を説明している。

## 目的・背景

- 大きな画像を一度に生成する際のぼけや構図のずれを抑え、キャラクターの移動や遮蔽を扱える場面を制作するためのワークフロー。

## 依存関係

- READMEではThree.js、Nano Banana 3、AIコーディングエージェントを使用する。画像生成APIキーを使わずWeb版GeminiやGoogle Flowで画像を受け渡す方法も作者が説明している。バージョン指定は取得範囲では不明。

## 実行条件

- Codex、Claude Code、Cursorなどのエージェントを想定。Three.js経由ではBlenderを必須としない。OS要件や具体的なインストール条件は取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Mode Aを選び、エージェントに部屋や街路の構成を伝える。既存の2D構図も利用できる。
2. 256×144の試験タイルを切り出し、1344×756に拡大して画像生成する。
3. キャラクターと並べて拡大確認し、承認したタイルを基準に周囲を順次生成する。
4. scripts/domino_v52.pyで継ぎ目を処理する。READMEでは --margin 12 を例示している。
5. 家具を変更する場合は背景を固定し、対象領域を別レイヤーとして抽出する。

## 変更履歴

- 2026-12-22: 初回登録
