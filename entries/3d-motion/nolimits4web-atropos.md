---
name: "Atropos"
genre: "3d-motion"
url: "https://github.com/nolimits4web/atropos"
flags: ["unverified"]
risk_notes: "元投稿が紹介するMotionとAtroposは別ライブラリ。投稿のlayoutIdやバネ設定はAtroposの仕様として扱わない。Atroposの具体的な依存パッケージと実行バージョン要件はREADMEに記載なし。"
repo: "nolimits4web/atropos"
stars: 3618
forks: 110
open_issues: 7
size_kb: 5167
language: "JavaScript"
created: "2021-05-11"
updated: "2026-10-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/naka_1717/status/2134536783329190394"]
fetched_at: "2026-12-21T10:54:54.612686+00:00"
---

# Atropos

## 出来ること

- JavaScript、React、Web Component向けに、タッチ操作に対応した3Dパララックスのホバー効果を作成するライブラリ。

## 目的・背景

- Web UIに立体感のあるホバー表現を加えるためのライブラリ。軽量という評価は作者の説明による。

## 依存関係

- 開発時はリポジトリのルートで npm install を実行する。個別の依存パッケージはREADMEに記載されていない。

## 実行条件

- 本番では package/ 内のJSとCSSを使用するよう作者が指定している。build/ は開発専用。Node.jsやnpmの必要バージョンはREADMEからは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで npm install を実行する。開発ビルドは npm run build:dev。デモは npm run core または npm run react。本番ビルドは npm run build:prod で、成果物は package/ に生成される。

## 変更履歴

- 2026-12-22: 初回登録
