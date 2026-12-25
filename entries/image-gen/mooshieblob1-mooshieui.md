---
name: "MooshieUI"
genre: "image-gen"
url: "https://github.com/Mooshieblob1/MooshieUI"
repo: "Mooshieblob1/MooshieUI"
license: "AGPL-3.0"
stars: 237
language: "TypeScript"
created: "2026-03-16"
updated: "2026-12-25"
forks: 24
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 38935
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2136424218481041807"]
fetched_at: "2026-12-25T17:01:22.969824+00:00"
---

# MooshieUI

## 出来ること

- ComfyUIを通じた画像・動画・音楽・3D生成を、ノードグラフを直接編集せずに使うためのインターフェース。画像からPixal3Dでテクスチャ付きメッシュ（GLB）、IdolでGaussian splatを作成する実験的機能があり、READMEでは既定で無効と説明されている。3D出力は内蔵ビューアーで確認でき、GLB・PLY・SPLATで書き出せる。画像編集、動画タイムライン、ギャラリー等の機能もREADMEに記載されている。

## 目的・背景

- READMEによると、ComfyUIのノードグラフの複雑さを隠し、ガイド付きのワークフローで生成できるようにすることを目的としている。

## 依存関係

- ComfyUIを利用する。デスクトップ版はTauri、アプリはSvelte 5とRustで構築されている。READMEにはNovelAI APIを使う画像生成も記載されており、利用者自身のAPIキーが必要とされている。

## 実行条件

- Tauriデスクトップ版はWindows、Linux、Apple Silicon搭載macOSに対応するとREADMEに記載。内蔵Webサーバーによるブラウザー／サーバー版もあり、LAN・Docker・モバイルUI向けの説明がある。ComfyUIを既に動かしているサーバーへの接続にも対応すると投稿本文にある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内するInstallationガイドから、デスクトップ、Docker、リモート／クラウドComfyUI、Apple Silicon macOSの該当手順を選ぶ。画像からの3D生成の設定と利用方法はImage to 3Dガイドを参照する。READMEではこの機能をexperimental、off by defaultとしている。

## 変更履歴

- 2026-12-25: 初回登録
