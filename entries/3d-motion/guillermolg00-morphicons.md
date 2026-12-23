---
name: "Morphicons"
genre: "3d-motion"
url: "https://github.com/guillermolg00/morphicons"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。"
repo: "guillermolg00/morphicons"
stars: 3331
forks: 108
open_issues: 5
size_kb: 1533
language: "TypeScript"
created: "2026-08-01"
updated: "2026-12-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135560775347675611"]
fetched_at: "2026-12-23T11:17:35.239215+00:00"
---

# Morphicons

## 出来ること

- SVGアイコン間の形状変化をスプリング物理でアニメーション化する。READMEではプロパティ変更、進行率の指定、命令的な操作の3方式を紹介している。

## 目的・背景

- 作者の説明では、形状間の回転・拡大縮小・平行移動を求め、それぞれを補間する。同じ形状の回転では回転として処理する。

## 依存関係

- READMEによるとコアのランタイム依存はゼロ。フレームワーク用バインディングでは対応フレームワークを利用する。Lucideのアイコンデータは lucide から読み込む。

## 実行条件

- React、Vue 3、Svelte 5、React Native、Astro、素のHTML向けの入口がある。React Nativeでは package exports 対応のMetroが必要。24×24以外のアイコンには fitIcon または svgToIcon を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install morphicons で導入する。morphicons/react から MorphIcon、lucide から Menu と X をインポートし、<MorphIcon icon={open ? X : Menu} /> として状態に応じて切り替える。

## 変更履歴

- 2026-12-23: 初回登録
