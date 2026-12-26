---
name: "sculta-gen"
genre: "image-gen"
url: "https://github.com/matrunchyk/sculta-gen"
repo: "matrunchyk/sculta-gen"
license: "MIT"
stars: 9
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 8313
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136522367144726789"]
fetched_at: "2026-12-26T04:24:59.480879+00:00"
---

# sculta-gen

## 出来ること

- READMEによると、画像から編集可能なパラメトリックCADのPythonスクリプトを生成し、scultaでコンパイル、headless BlenderでPBR処理してGLBを作成する。Three.js向けのリグ機能として、ピボット、ヒンジ、スライド・回転軸、発光ライト、色を変更できるpaint_*マテリアルを挙げている。

## 目的・背景

- 画像をゲーム向けのリグ付き3D GLBに変換することを目的としてREADMEで紹介されている。

## 依存関係

- READMEに記載された構成は、sculta 0.5.1、headless Blender、Three.js。DockerイメージにはscultaとBlenderが含まれると記載されている。

## 実行条件

- READMEはDocker起動例を掲載し、CPUのみで動作すると説明している。生成方法としてクラウドAPIキー、ローカルCLIサブスクリプション用bridge、ngrok経由の分散workerを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`docker run -d --name sculta-gen -p 8000:8000 -v sculta-jobs:/data -e OPENAI_API_KEY="$OPENAI_API_KEY" matrunchyk/sculta-gen:latest --serve --dashboard` で起動する。ダッシュボードを開いて画像を投入する手順が案内されている。

## 変更履歴

- 2026-12-26: 初回登録
