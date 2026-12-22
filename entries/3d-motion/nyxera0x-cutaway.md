---
name: "cutaway"
genre: "3d-motion"
url: "https://github.com/Nyxera0x/cutaway"
repo: "Nyxera0x/cutaway"
license: "MIT"
stars: 657
language: "JavaScript"
created: "2026-11-06"
updated: "2026-11-06"
forks: 100
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 14915
archived: false
flags: ["unverified"]
risk_notes: "投稿の「BlenderとPythonで3D背景を自作」という説明と、READMEが示すClaude Code・three.jsを使う手順との関係は確認できない。投稿の制作方法として結び付けない。README記載の機能・方法は独立実測していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okome_ai_lab/status/2134234704203403356"]
fetched_at: "2026-12-21T23:11:48.570155+00:00"
---

# cutaway

## 出来ること

- READMEでは、画像をもとにthree.jsでコード記述の3Dオブジェクトを作り、部品ごとの分解映像を生成するClaude Code用skillと説明している。画像を直接取り込むのではなく、見た目を参照して再構築する。

## 目的・背景

- 画像生成だけでなく、コードで構成した3D表現を使って、部品単位の分解・復元を含む映像を作る方法を提供する。

## 依存関係

- Node.js 20以上。READMEの手順ではインストール後に `npm install` と `npx playwright install chromium` を実行する。映像生成にはffmpeg、音声にはPython 3が必要と記載されている。

## 実行条件

- Claude Codeにskillを追加して利用する。例のHTML生成は `node sims/build.mjs tarantula-film` などで実行する。映像は `sims/capture.mjs` でフレームごとにレンダリングするとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add Nyxera0x/cutaway -g -a claude-code` で追加する。2. インストール先で一度 `npm install && npx playwright install chromium` を実行する。3. Claude Codeに画像を渡し、分解可能な3Dオブジェクトや映像の作成を自然文で依頼する。静止画で確認してから映像化する例もREADMEにある。

## 変更履歴

- 2026-12-22: 初回登録
