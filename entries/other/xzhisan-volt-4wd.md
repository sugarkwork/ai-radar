---
name: "电光四驱 · VOLT 4WD"
genre: "other"
url: "https://github.com/Xzhisan/volt-4wd"
repo: "Xzhisan/volt-4wd"
stars: 51
forks: 23
open_issues: 3
size_kb: 19013
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:14:01.330345+00:00"
---

# 电光四驱 · VOLT 4WD

## 出来ること

- ブラウザーで遊べる3Dアーケードレーシングゲーム。READMEによると、40台、9コース、32のショートカットがあり、ドリフト競走、アイテム戦、タイムアタックを収録。車や塗装、コース、演出、描画、操作、音響などのソースファイルも案内されている。

## 目的・背景

- 作者は、子どもの頃に思い描いた四駆車のコースをブラウザー上で遊べるゲームにしたと説明している。投稿では、VOLT 4WDの `race.js` にある `c.turbo` の値を変更する例を紹介しているが、この具体的な変更値や効果は添付READMEでは確認できない。

## 依存関係

- READMEは、ソースからのビルドにnpm依存関係はないと記載。ローカルでサイト全体をデバッグする手順にはPythonのHTTPサーバーを使う例がある。

## 実行条件

- READMEによると、配布HTMLはWebGL 2対応のデスクトップブラウザーで開いて遊べる。スマートフォンではオンライン版を推奨。開発コマンドはNode.js 24で検証済みと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして `cd volt-4wd` の後に `node build.mjs`、`node checks.mjs` を実行する。ビルド済みの `docs/play/index.html` を開けば試遊できる。変更箇所の案内では、ドリフト・ニトロ・AI・精算は `src/race.js` など、車体・ホイール・塗装は `src/cars.js`、`src/coachwork.js`、`src/paint.js` などを参照。

## 変更履歴

- 2026-12-31: 初回登録
