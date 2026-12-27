---
name: "PMP (Polygon Mesh Processing Library)"
genre: "other"
url: "https://github.com/pmp-library/pmp-library"
flags: ["unverified"]
risk_notes: "依存ライブラリ、対応OS、必要な実行環境の詳細は添付READMEに記載がなく確認できない。"
repo: "pmp-library/pmp-library"
stars: 1529
forks: 226
open_issues: 18
size_kb: 31538
language: "C++"
created: "2017-09-30"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 44
commits_90d: 74
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131960945786401195"]
fetched_at: "2026-12-27T04:55:30.194998+00:00"
---

# PMP (Polygon Mesh Processing Library)

## 出来ること

- ポリゴン表面メッシュの処理・可視化を行うC++ライブラリ。メッシュデータ構造、decimation・remeshing・subdivision・smoothingなどのアルゴリズム、ビューアを備えるとREADMEに記載されています。JavaScriptへのクロスコンパイルにも対応すると説明されています。

## 目的・背景

- ポリゴン表面メッシュを処理・可視化するためのオープンソースライブラリです。研究用途ではREADME記載のソフトウェア引用情報を参照できます。

## 依存関係

- 添付READMEでは依存ライブラリの一覧を確認できません。

## 実行条件

- READMEにはCMakeとmakeを使うビルド手順があります。必要なOS、コンパイラの版、その他の実行条件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`cd pmp-library && mkdir build && cd build && cmake .. && make`で構成・ビルドします。READMEの例では`./mpview ../data/off/bunny.off`でメッシュ処理アプリを起動します。独自ツールでは`pmp::SurfaceMesh`を作成し、`pmp::read`でOBJを読み込み、`pmp::write`でOBJを書き出す例があります。

## 変更履歴

- 2026-12-27: 初回登録
