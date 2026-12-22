---
name: "每天一个设计风格 · Design Style"
genre: "other"
url: "https://github.com/guanmo-ai/design-style"
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上で不明。素材の再利用・再配布条件は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "guanmo-ai/design-style"
stars: 736
forks: 55
open_issues: 5
size_kb: 3001403
language: "TypeScript"
created: "2026-10-20"
updated: "2026-11-30"
archived: false
license: "unknown"
commits_30d: 7
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2135315675790893349"]
fetched_at: "2026-12-22T14:20:02.153260+00:00"
---

# 每天一个设计风格 · Design Style

## 出来ること

- デザイン風格とレイアウトの資料を閲覧できる。READMEでは配色・書体・版式・設計ルール・AIプロンプト・SVG・動画ソース・制作記録を案内している。

## 目的・背景

- 人間の制作に向けた着想と、AIに与える美的参考・設計制約を整理する。Bauhaus、Swiss Style、Bento Gridなどを収録。

## 依存関係

- 画廊はNode.js 22.12以上とログイン済みGitHub CLIが必要。制作・レンダリングにはNode.js 22.12以上、Python 3.10以上、ffmpeg、Gitを使用。READMEの制作手順にはnumpy、scipy、Pillow、fonttools、matplotlibとPlaywright Chromiumの導入もある。

## 実行条件

- 画廊閲覧にはレンダリング依存関係のインストールは不要。制作時はフォント取得と依存パッケージのインストールを行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、画廊では `npm run gallery:setup`、`npm run gallery:sync`、`npm run gallery:build`、`npm run gallery:serve` を順に実行する。制作する場合はリポジトリをcloneし、`npm ci`、`npm run fonts`、`pip install -r requirements.txt` を実行。`npm run studio` でプレビューし、`npm run render:001` で動画を生成する手順が掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
