---
name: "PhotoSkin"
genre: "coding-agent"
url: "https://github.com/EddizEge/photoskin"
flags: ["unverified"]
risk_notes: "作者のサイズ・表示時間の比較値はREADME記載の測定条件に限られ、独立検証していない。READMEではWindows 11で試行とされ、macOS・Linux・実機スマートフォンは未試行。無料Googleプランで必要な画像生成量を賄えるかは未確認。"
repo: "EddizEge/photoskin"
stars: 55
forks: 3
open_issues: 0
size_kb: 8471
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138953385852481941"]
fetched_at: "2027-01-01T13:07:57.523861+00:00"
---

# PhotoSkin

## 出来ること

- Claude Code用のskill。既存のthree.jsモデルを複数視点から撮影し、画像生成器または手持ちの画像を使って表面の色・傷・摩耗などを数値データとshaderに変換する。生成結果は画像テクスチャではなくコードとして扱い、ページ実行中に同じメッシュ上で複数の表面状態を混ぜられる。

## 目的・背景

- Webページ上で、近寄っても細部を表示でき、実行中に変化させられる表面を小さなダウンロード量で扱うための手法として説明されている。READMEでは木・革・鉄に向き、ガラス・鏡・クロームには向かないとしている。形状や凹凸は生成せず、未撮影箇所は同じ素材の反復で補う。細部は画像からそのまま複製するのではなく描画する。

## 依存関係

- Claude Code、Googleのagy（Antigravity CLI。作者は有料Google AIプランを推奨）または手動画像入力・別の画像生成コマンド、Python 3.9以上、numpy、Pillow、three.jsを使うページが必要。自動撮影にはNode 22以上とChromeまたはEdgeが必要。利用者が完成ページを閲覧する際にGoogleプランは不要とREADMEに記載。

## 実行条件

- three.js r163以上のWebGLRendererが対象。WebGPU版、Blender、ゲームエンジンには未対応。README記載の試行環境はWindows 11、Python 3.12、Node 24、Chrome、three.js r174。macOS、Linux、実機スマートフォンは未試行。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeに「Install this skill and make my shield model look real: https://github.com/EddizEge/photoskin」と依頼するか、リポジトリを `~/.claude/skills/photoskin` に配置する。手動では、ページを `helpers/shoot.mjs` で撮影し、`scripts/generate.py` で表面画像を生成、`scripts/as_code.py` で `surface.json` を作る。READMEには `--manual` と `--cmd` の代替入力方法、および `helpers/page.py` でページを組み立てる例も記載されている。

## 変更履歴

- 2027-01-01: 初回登録
