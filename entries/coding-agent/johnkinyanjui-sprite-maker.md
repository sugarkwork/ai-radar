---
name: "Sprite Studio (sprite-maker)"
genre: "coding-agent"
url: "https://github.com/JohnKinyanjui/sprite-maker"
repo: "JohnKinyanjui/sprite-maker"
license: "MIT"
language: "Rust"
created: "2026-08-09"
updated: "2026-09-24"
archived: false
flags: ["unverified"]
risk_notes: "元投稿にあるスプライトシートのレイアウト・パディング・ピボット・JSONメタデータ出力、および透明度・パレット・ループの検査機能は、提供されたREADME本文では確認できないため、掲載内容に含めない。実用性と再現性は未確認。"
stars: 503
forks: 66
open_issues: 1
size_kb: 4428
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122208041491673522"]
fetched_at: "2026-12-21T16:08:01.089848+00:00"
---

# Sprite Studio (sprite-maker)

## 出来ること

- 公式READMEでは、デスクトップ上のワークスペースで2Dゲーム素材を生成・整理し、アニメーション、テスト、書き出しを行うツールと説明されている。チャットで素材を生成し、画像を確認し、AIでフレームを順次生成するアニメーションや、点とカプセル状のボーンを使うリグを扱える。プロンプトから生成した素材をPNGシートとメタデータとして書き出す手順も記載されている。

## 目的・背景

- READMEは、見栄えのよい画像を作るだけでなく、キャラクターの同一性、透明部分、縮尺、パレット、ファイル構成、動作ループも含めてゲーム素材として整えることを目的として挙げている。元ファイルと生成時の会話を作業とともに保持する設計だと説明している。

## 依存関係

- READMEによると、Tauri、Svelte、Rust、SQLiteを使用し、生成機能にはインストール済みのCodex、Cursor、またはAntigravity CLIを利用する。

## 実行条件

- READMEにはmacOS、Windows、Linux対応とある。AndroidとiOSは対象外。利用可能な入力・出力自然言語はREADMEから確認できない。

対応言語: READMEには英語・イタリア語のユーザーガイドがある。アプリの生成機能が受け付ける自然言語や、生成出力の対応言語は不明。（出典: https://github.com/JohnKinyanjui/sprite-maker）
日本語対応: READMEに日本語ガイドまたは生成機能の日本語対応を示す記載はなく、日本語対応は不明。（出典: https://github.com/JohnKinyanjui/sprite-maker）

## 最短手順

- READMEの概要手順: 1. チャットで素材を生成する。 2. 出力をスプライトビューアーで確認する。 3. 必要なら動きを指示してアニメーションを生成する。 4. キャラクターの基準画像をanchorにし、フレームを基準に合わせて位置を調整してAcceptする。 5. ループをテストし、PNGシートとメタデータを書き出す。

## 変更履歴

- 2026-12-22: 初回登録
