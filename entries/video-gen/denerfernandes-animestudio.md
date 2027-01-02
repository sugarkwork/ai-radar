---
name: "animeStudio"
genre: "video-gen"
url: "https://github.com/denerFernandes/animeStudio"
repo: "denerFernandes/animeStudio"
license: "MIT"
stars: 66
language: "TypeScript"
created: "2026-10-09"
updated: "2027-01-01"
forks: 31
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 282751
archived: false
flags: ["unverified"]
risk_notes: "投稿の「free tools」という説明について、READMEでは利用料金や全機能の無料条件を確認できない。デスクトップ版は未署名ビルドと記載されている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RealMarvelX/status/2138675955216335111"]
fetched_at: "2027-01-02T06:16:49.721843+00:00"
---

# animeStudio

## 出来ること

- コードまたはシーン記述から、キャラクター、演技、アニメーション、背景、照明、エフェクトを組み合わせた動画を作成できる。READMEはSVGフレームの出力と、CLIによるMP4等の動画レンダリングを案内している。AIエージェント連携用のskillsも用意されている。

## 目的・背景

- READMEでは「Cartoon animation from code」と説明し、シーンをJSONまたはTypeScriptで記述して動画を作るプロジェクトとして紹介している。

## 依存関係

- READMEのQuick startでは `@anime-studio/core` と `@anime-studio/kit` のインストールを案内している。動画作成にはffmpegが必要。

## 実行条件

- Quick startの記載はNode.js 22以降とffmpeg。デスクトップ版はmacOS、Windows、Linux向けビルドが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以降とffmpegを用意し、`npm install @anime-studio/core @anime-studio/kit` を実行する。READMEの例のようにシーンを記述して `node wave.mjs` を実行し、`npx @anime-studio/cli video wave.scene.json -o wave.mp4` で動画を書き出す。

## 変更履歴

- 2027-01-02: 初回登録
