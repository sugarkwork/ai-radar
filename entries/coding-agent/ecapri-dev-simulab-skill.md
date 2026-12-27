---
name: "SIMULAB"
genre: "coding-agent"
url: "https://github.com/ecapri-dev/simulab-skill"
repo: "ecapri-dev/simulab-skill"
license: "MIT"
stars: 117
language: "JavaScript"
created: "2026-11-16"
updated: "2026-11-24"
forks: 16
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2530
archived: false
flags: ["unverified"]
risk_notes: "効果や出力品質は作者のREADME上の説明であり、独立した実機検証は確認していない。READMEでは動画出力にffmpegが必要とされるが、その他の出力条件の詳細はここに添付された情報だけでは確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124465468299677851"]
fetched_at: "2026-12-27T02:15:11.232187+00:00"
---

# SIMULAB

## 出来ること

- Claude Code向けスキル。アイデアから、章ごとに説明し、利用者がパラメーターを操作できるインタラクティブな3D実験室のHTMLページを作る方法を案内する。READMEには、実際の機械を扱うポスターモード、作例、ビルド例も掲載されている。作者は同じコードから音声付き60 fps動画を出力できると説明しているが、独立検証はない。

## 目的・背景

- 動く部品と数値を軸に、出典のある数値を先に用意し、それ以外は仮定と明示して、操作しながら学べる3D教材を作る方法をまとめている。

## 依存関係

- インストール手順ではNode.js、Python、npm、pip、Playwright Chromiumの導入を案内。動画にはffmpegが必要。ポスターモードは同梱のthree.jsを使うとREADMEに記載されている。

## 実行条件

- README記載の必要環境はNode.js 20以降、Python 3、Chrome。動画出力にはffmpegが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add ecapri-dev/simulab-skill -g -a claude-code` でインストールする。
2. インストール先で `npm install`、`pip install -r requirements.txt`、`npx playwright install chromium` を実行する。
3. Claude Codeで `/simulab` に続けて作りたい教材を自然文で指示する。
4. 例をビルドする場合は `node tools/build.mjs demos/labE1-espresso` を実行する。

READMEの9段階の方法では、数値の出典を描画前に用意し、未出典の値は仮定と表示する。入力1つの純粋関数としてモデルを作り、章を対比で構成し、操作部を設け、コンタクトシートでレビューしてからプレビューと動画出力へ進む。

## 変更履歴

- 2026-12-27: 初回登録
