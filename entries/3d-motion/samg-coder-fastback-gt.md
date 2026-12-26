---
name: "Fastback GT"
genre: "3d-motion"
url: "https://github.com/SamG-Coder/Fastback-GT"
repo: "SamG-Coder/Fastback-GT"
license: "unknown"
stars: 24
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-23"
forks: 4
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 21043
archived: false
flags: ["unverified"]
risk_notes: "編集可能な元シーンはこのWebリポジトリに含まれず、READMEでは別管理とされている。リポジトリのライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132724842344423596"]
fetched_at: "2026-12-26T10:36:35.074823+00:00"
---

# Fastback GT

## 出来ること

- READMEによると、公開GLBを使った車体の3Dビューアで、回転・拡大縮小、塗装仕上げの選択、左右ドアの開閉、上面からの確認ができる。ドアは60°まで開く。ビューアの操作にはWebGL 2が必要。

## 目的・背景

- READMEでは、2枚の生成参照画像を使って制作したオリジナルの1960年代風グランドツアラーとして紹介されている。車体には参照画像を貼り付けず、実形状を用いたと作者が説明している。カメラ合わせやガイドカーブ、パネル開口、組み立て時の動作確認を制作上の検討事項として挙げている。

## 依存関係

- ローカル実行にはNode.js 24とnpmを使用する。READMEはThree.js、meshoptimizer、Manrope、Bodoni Modaのライセンス文書が各デプロイに含まれると記載している。

## 実行条件

- 公開GLBがビューアの実行に使われ、元の編集可能なシーンはこのWebリポジトリとは別に管理されている。ローカルでは `npm ci` の後に `npm run dev` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Node.js 24とnpmを用意して `npm ci`、`npm run dev` を実行する。ブラウザー上でドラッグまたは矢印キーで回転し、スクロール・ピンチまたは+/-で拡大縮小する。

## 変更履歴

- 2026-12-26: 初回登録
