---
name: "Workout Guide"
genre: "link-asset"
url: "https://github.com/bryllim/workout-guide"
repo: "bryllim/workout-guide"
license: "MIT"
stars: 1466
language: "Astro"
created: "2026-08-24"
updated: "2026-08-26"
forks: 205
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 39859
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Ryrenz/status/2122179105156141533"]
fetched_at: "2026-12-20T19:18:43.887666+00:00"
---

# Workout Guide

## 出来ること

- 302種のエクササイズについて、一貫した3フレームのイラストを収録した、型付きでフレームワークに依存しないnpmパッケージです。READMEは、計906点の透明な512×512 SVGと、検索可能な静的ギャラリーを記載しています。`getExercise`、`searchExercises`、`getAssetUrl`の使用例が掲載されています。

## 目的・背景

- READMEによると、元のポーズ画像はCC BY-SA 4.0のEverkinetic由来で、Bryl Limがエクササイズとアニメーション用フレームを追加し、素材とメタデータを整理したプロジェクトです。

## 依存関係

- READMEのパッケージ利用例ではnpmを使います。リポジトリ全体をローカル実行する場合の手順は`npm install`、`npm run check`、`npm run dev`です。

## 実行条件

- READMEはnpmワークスペースのモノレポであることを示しています。パッケージの型付きAPI例はTypeScriptです。対応ランタイムや最低バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`npm install @bryllim/workout-guide`で導入し、`@bryllim/workout-guide`から`getExercise`、`searchExercises`、`getAssetUrl`をインポートします。例では`getExercise('push-up')`で種目を取得し、`searchExercises('chest', { equipment: 'bodyweight' })`で検索、`getAssetUrl('push-up', 1)`でフレームURLを取得します。

## 変更履歴

- 2026-12-20: 初回登録
