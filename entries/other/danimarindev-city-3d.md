---
name: "City 3D"
genre: "other"
url: "https://github.com/danimarindev/city-3d"
repo: "danimarindev/city-3d"
stars: 14
forks: 2
open_issues: 0
size_kb: 98568
language: "TypeScript"
created: "2026-12-26"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 45
commits_90d: 45
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138545693577162962"]
fetched_at: "2026-12-31T13:16:39.127798+00:00"
---

# City 3D

## 出来ること

- 地図上の場所から地形、水面、建物を含む3Dシーンを作成し、PNG画像またはGLBモデルとして保存できます。3Dプリント向けには、道路や水面を刻んだソリッドなSTL地形モデルを80、120、160 mm幅で出力できます。表示スタイルの切り替えや、24時間分の照明変化を10秒で表示する機能もREADMEに記載されています。

## 目的・背景

- ブラウザー上で地図上の場所を3Dモデル化し、表示、共有、画像・モデル・3Dプリント用データの出力を行うプロジェクトです。READMEでは、地形、建物、ランドマークなどを用いてシーンを構成すると説明されています。

## 依存関係

- READMEによると、Next.js、React、TypeScript、MapLibre GL、Three.jsを使用します。地図検索にはPhoton、地図タイルにはOpenFreeMapを使用し、新しい場所を閲覧するにはインターネット接続が必要です。

## 実行条件

- Node.js 22.13以降とBun 1.3が必要です。リポジトリのルートで `bun install --frozen-lockfile`、続けて `bun run dev` を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 地図で場所を検索するか地点を選択し、必要に応じて範囲を調整します。GLBはShareからダウンロードし、STLはShare → 3D print · STLを選んで幅を指定します。STLはスライサーで単位をmmにし、平らな底面をベッド側に置くようREADMEが案内しています。細い塔や狭い隙間はレイヤープレビューで確認してください。

## 変更履歴

- 2026-12-31: 初回登録
