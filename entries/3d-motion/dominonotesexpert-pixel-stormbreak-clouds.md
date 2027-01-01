---
name: "Stormbreak — 4-Layer Painted Pixel Cloud Fly-Through Lab"
genre: "3d-motion"
url: "https://github.com/dominonotesexpert/pixel-stormbreak-clouds"
repo: "dominonotesexpert/pixel-stormbreak-clouds"
license: "MIT"
stars: 1
language: "HTML"
created: "2026-12-31"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 26824
archived: false
flags: ["unverified"]
risk_notes: "READMEの概要は4レイヤーとする一方、操作説明・手順表は5ステップを示している。これはレイヤー数と工程数の違いとして記載されているが、README内で表現に揺れがある。60 FPS等の性能や描画効果は独立検証されていない。Godotシェーダーの利用条件はREADMEのMIT記載だけでは個別ファイルについて確定できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138640065303630009"]
fetched_at: "2027-01-01T08:08:50.558838+00:00"
---

# Stormbreak — 4-Layer Painted Pixel Cloud Fly-Through Lab

## 出来ること

- READMEによると、WebGL2のブラウザー実験では雲のレイヤー表現と2Dマスクの比較、手動飛行、レイヤー切替、解像度切替、雷の発生ができる。Godot 4.x向けシェーダーとC++17のオフライン参照レンダラーも含む。

## 目的・背景

- ピクセルアートの雲を平面的なアルファマスクやちらつくプロシージャルノイズに頼らず表現する課題に対し、手描きの雲素材を複数の2.5D深度に配置する方法を説明する。これはREADMEに記載された制作者の目的と説明であり、独立した画質評価ではない。

## 依存関係

- ブラウザー実験はWebGL2対応ブラウザーが必要。オフライン描画のREADME記載要件はC++17コンパイラー、ImageMagick 7（magick）、ffmpeg、Python 3（標準ライブラリーのみ）。

## 実行条件

- READMEはブラウザー実験をデスクトップおよびモバイルのWebGL2ブラウザー向けとし、index.htmlをダウンロードしてオフラインで開く方法も記載する。GodotシェーダーはGodot 4.xのColorRectまたはShaderMaterialに適用する手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Godot 4.xでは shaders/pixel_stormbreak_clouds.gdshader を ColorRect または ShaderMaterial に設定し、sunlit background用bg_tex、painted storm clouds用storm_tex、pixel craft RGBA用craft_texを接続する。オフライン参照動画は render_offline.sh に実行権限を付け、bash render_offline.sh を実行する。

## 変更履歴

- 2027-01-01: 初回登録
