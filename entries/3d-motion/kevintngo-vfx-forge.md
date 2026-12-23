---
name: "VFX Forge"
genre: "3d-motion"
url: "https://github.com/kevintngo/vfx-forge"
repo: "kevintngo/vfx-forge"
license: "MIT"
language: "JavaScript"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
stars: 55
forks: 8
open_issues: 0
size_kb: 235165
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "READMEによるとシーンは重く、強力なグラフィックスチップが必要です。実行性能は環境によって異なります。また、複数の効果に明るい点滅が含まれるとの注意があります。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135616393165074933"]
fetched_at: "2026-12-23T20:02:05.639504+00:00"
---

# VFX Forge

## 出来ること

- READMEでは、WebGL2とGLSLで一から作られた、ブラウザー向けのリアルタイム視覚効果15種類を案内しています。炎、雲、岩、木、空などをシェーダーで計算し、画像テクスチャ、3Dモデルファイル、ライブラリを使わないと説明しています。効果は固定時間ステップとシード付き乱数を使い、同じ時点を再描画できるとREADMEに記載されています。

## 目的・背景

- ブラウザーで動く視覚効果のギャラリーと、独自の効果を作成するためのエンジンを提供するプロジェクトです。READMEには、効果の作成と静止画・動画のレンダリングを扱うエンジンガイド、および地形や素材などを扱うワールドガイドが案内されています。

## 依存関係

- READMEによると、ライブラリは不要です。ローカルで実行する場合の代替手順としてPython 3のHTTPサーバーを案内しています。

## 実行条件

- README記載の条件は、WebGL2に対応したデスクトップブラウザーです。シーンは重く、強力なグラフィックスチップが必要とされています。動作が遅い場合は画面下部の品質設定を下げるよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone --single-branch https://github.com/kevintngo/vfx-forge.git` を実行し、`cd vfx-forge` で移動します。`index.html` をWebGL2対応デスクトップブラウザーで開きます。ローカルサーバーを使う場合は `python3 -m http.server 8000` を実行してブラウザーからアクセスします。単一効果は `index.html?effect=meteor` で開けるとREADMEにあります。

## 変更履歴

- 2026-12-23: 初回登録
