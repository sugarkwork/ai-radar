---
name: "Malina"
genre: "other"
url: "https://github.com/aablinov/malina"
repo: "aablinov/malina"
flags: ["unverified"]
risk_notes: "unverified：実用・再現性は未確認。機能はREADMEの記述に基づく。"
stars: 10
forks: 0
open_issues: 0
size_kb: 54870
language: "TypeScript"
created: "2026-10-21"
updated: "2026-11-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122842471424258496"]
fetched_at: "2026-12-23T08:38:15.438556+00:00"
---

# Malina

## 出来ること

- 作者によると、ソロ・ネットワーク協力プレイ、タワーディフェンス、レベル編集に対応。エディターには179個の配置済みパーツ、移動・回転・拡縮、Undo、Playボタンがある。

## 目的・背景

- 家族や友人と遊びながら、TypeScriptとJSONでマップやバランスを変更できるゲーム。作者はwikiを参照したコーディングエージェントによるマップ制作も紹介している。

## 依存関係

- READMEではTypeScript、three.js、Vite、Node、Web Audio、サーバー側のSQLiteを説明している。Nodeのバージョンはmise.tomlを参照。

## 実行条件

- NodeとChrome、Safari、Firefoxなどの現代的なブラウザー。開発時はゲームサーバーが8787、Viteが5173を使用するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. mise.tomlに指定されたNodeを用意する。
2. リポジトリで `npm install` を実行する。
3. `make play` でビルドとサーバー起動を行う。
4. ブラウザーでメニューを開き、Editorまたは `?dev=editor` を選ぶ。
5. AIで制作する場合は `wiki/index.md` とレベル形式の設計資料を参照し、`src/level/*-map.ts` に生成器を追加、`scripts/export-map.ts` で出力してゲーム内で確認する。

## 変更履歴

- 2026-12-23: 初回登録
