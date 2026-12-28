---
name: "LobeHub Live2D Studio"
genre: "3d-motion"
url: "https://github.com/lobehub/live2d-editor"
repo: "lobehub/live2d-editor"
license: "MIT"
stars: 101
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-28"
forks: 10
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 96566
archived: false
flags: ["unverified"]
risk_notes: "自動分割はREADME記載のローカルヒューリスティックで、正面または少し横向きのアニメ調キャラクター、明瞭な顔、髪色に近すぎない肌色を前提とする。分割結果の品質や各機能の実用性は独立検証していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137262246354895033"]
fetched_at: "2026-12-28T11:32:07.828271+00:00"
---

# LobeHub Live2D Studio

## 出来ること

- イラストをパーツに分割し、各パーツのメッシュ、デフォーマー、物理演算を使ってLive2D風のキャラクターとして表示する。目・口・表情、髪や布の揺れを扱い、PNGレイヤーまたはZIPを読み込み、リグをJSON、パーツをPNGパックで書き出せる。README記載の機能であり、効果は独立検証していない。

## 目的・背景

- 単一イラストからブラウザー上で動くキャラクターを作成し、アプリへの組み込みにも使えるエディターとして説明されている。READMEは処理がブラウザー内で完結し、Cubism SDK、バックエンド、APIキーを必要としないとしている。

## 依存関係

- READMEの起動手順はNode.js 20以降、pnpm、WebGL2対応ブラウザーを要求する。コマンドラインのサンプル書き出しはNode.js 22.6以降。

## 実行条件

- README記載の開発起動手順は `git clone`、`pnpm install`、`pnpm dev`。単一画像はPNG/JPG/WebP、レイヤー読み込みはPNG（ZIPまたは複数ファイル）。画像は長辺1024px以下に縮小され、長辺512px以上、顔幅80px以上が推奨される。

対応言語: READMEに列挙されるUI言語は中国語、日本語、英語。（出典: https://github.com/lobehub/live2d-editor）
日本語対応: READMEはUIが日本語に対応すると記載。（出典: https://github.com/lobehub/live2d-editor）

## 最短手順

- READMEの手順に従いリポジトリを取得して `pnpm install`、`pnpm dev` を実行し、WebGL2対応ブラウザーで開く。画像をページへドロップするか、レイヤーPNG/ZIPを読み込み、分割結果を調整してからJSONまたはPNGパックを書き出す。

## 変更履歴

- 2026-12-28: 初回登録
