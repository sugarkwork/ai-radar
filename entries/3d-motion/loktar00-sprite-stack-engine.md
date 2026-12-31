---
name: "Sprite stack engine"
genre: "3d-motion"
url: "https://github.com/loktar00/sprite-stack-engine"
repo: "loktar00/sprite-stack-engine"
license: "MIT"
stars: 92
language: "JavaScript"
created: "2026-11-22"
updated: "2026-12-05"
forks: 18
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 44
size_kb: 122115
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値はプロジェクト所有者による測定として記載されており、独立した再測定ではありません。GPU・ブラウザー・設定により結果は変わります。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2125922608529183071"]
fetched_at: "2026-12-31T04:00:57.249246+00:00"
---

# Sprite stack engine

## 出来ること

- WebGL2でテクスチャ付きの平面スライスを描画し、平行投影または透視投影でカメラを回転・傾斜・ズームできます。READMEには、隠面除去、ボクセル描画、オーバードローのヒートマップとフラグメント数表示、解像度・品質設定、影・アンビエントオクルージョン・ブルームなどの切り替えが記載されています。

## 目的・背景

- スプライトスタックの自由なカメラ角度での見え方とオーバードローを、数値で確認するためのプロジェクトです。READMEによると、測定した傾斜よりカメラを下げるとボクセル描画へ切り替え、地面近くまでスタックの形状を保つ設計です。

## 依存関係

- READMEには「plain WebGL2, with no libraries」とあり、ライブラリを使わない構成と説明されています。

## 実行条件

- WebGL2対応ブラウザーで `index.html` を開きます。READMEでは、ファイルシステムから直接実行でき、インストールやビルドは不要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `index.html` をWebGL2対応ブラウザーで開く。2. ドラッグでカメラを回転・傾斜し、ホイールでズームする。3. `H` で隠面除去の切り替え、`O` でオーバードローヒートマップ、`M` でフレームごとのフラグメント数表示を操作する。

## 変更履歴

- 2026-12-31: 初回登録
