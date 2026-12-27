---
name: "tailwindcss-motion"
genre: "other"
url: "https://github.com/romboHQ/tailwindcss-motion"
repo: "romboHQ/tailwindcss-motion"
license: "MIT"
stars: 3341
language: "TypeScript"
created: "2024-09-20"
updated: "2026-02-12"
forks: 39
open_issues: 38
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 401
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:29:38.496652+00:00"
---

# tailwindcss-motion

## 出来ること

- Tailwind CSSプロジェクトの要素にアニメーションを付けるプラグイン。独自キーフレームを定義せず、各種のアニメーション用ユーティリティクラスを使う方式で、例として `motion-translate-x-in-25 motion-opacity-in-0` やプリセット `motion-preset-fade` がREADMEに示されている。

## 目的・背景

- READMEでは、Tailwind内でアニメーションを簡潔な構文で指定できるライブラリとして紹介されている。

## 依存関係

- npmパッケージ `tailwindcss-motion` と Tailwind CSS。READMEの導入例ではnpmでパッケージを追加し、Tailwind設定の `plugins` に登録する。

## 実行条件

- READMEはnpmによる導入と `tailwind.config.js` への登録例を掲載し、CommonJS形式とESM形式の設定例を示す。対応するTailwind CSSのバージョンやNode.jsのバージョン要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i -D tailwindcss-motion` を実行する。
2. `tailwind.config.js` の `plugins` に `require('tailwindcss-motion')` を追加する。ESMの場合は `import tailwindcssMotion from "tailwindcss-motion"` として `plugins: [tailwindcssMotion]` を設定する。
3. 要素に `motion-translate-x-in-25 motion-opacity-in-0` などのクラスを指定する。プリセットを使う例として `motion-preset-fade` も記載されている。

## 変更履歴

- 2026-12-27: 初回登録
