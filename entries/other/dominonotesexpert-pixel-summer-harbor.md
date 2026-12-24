---
name: "Summer Harbor — 6-Layer Pixel Water & Cozywater Wake Lab"
genre: "other"
url: "https://github.com/dominonotesexpert/pixel-summer-harbor"
repo: "dominonotesexpert/pixel-summer-harbor"
license: "unknown"
stars: 52
language: "HTML"
created: "2026-12-20"
updated: "2026-12-21"
forks: 8
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 6941
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能・再現性は独立検証していません。リポジトリのライセンス欄はunknownですが、READMEはプロジェクトコードとWebGL2デモをMITと記載しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2136069394052559003"]
fetched_at: "2026-12-24T22:00:44.490027+00:00"
---

# Summer Harbor — 6-Layer Pixel Water & Cozywater Wake Lab

## 出来ること

- WebGL2ブラウザーラボとGLSLフラグメントシェーダーを提供。水面を6つのピクセル固定レイヤー（深度・Voronoiコースティクス、ピクセル波紋と日光グリント、反射、岸・桟橋の泡、4点浮力、航跡と飛沫）で描画し、レイヤー切替、ベース水面との分割比較、船の操舵、シェーダーのコピーができるとREADMEに記載。

## 目的・背景

- 固定視点のピクセルアート港を、全面流体ソルバーなしで動きのある水面にする構成。岸線や桟橋の距離に基づく解析的な波・泡と、Cozywater由来の浮力・航跡処理を組み合わせる。READMEでは、解析的航跡は軽量かつ決定的な一方、桟橋や岩で物理的に反射しないと説明している。

## 依存関係

- ブラウザーラボは外部依存なしとREADMEに記載。オフライン参照レンダラーにはNode.js 24以降、npm、C++17コンパイラ、ImageMagick 7（magick）、ffmpeg、ffprobeが必要。

## 実行条件

- WebGL2対応のデスクトップまたはモバイルブラウザーでライブ版を開くか、index.htmlをダウンロードしてオフラインで開く。README記載のオフライン動画生成手順には上記ツールが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ライブ版を開き、Wで分割比較、WASD／矢印キーまたは水面のクリック・ドラッグで船を操作、1〜6でレイヤーを切り替える。GLSLはブラウザーのコピー操作またはshaders/summer_harbor_water.fragから参照。参照動画をローカル生成する場合はREADME記載の環境を用意し、bash render.shを実行する。

## 変更履歴

- 2026-12-24: 初回登録
