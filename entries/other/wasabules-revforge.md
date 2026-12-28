---
name: "Revforge"
genre: "other"
url: "https://github.com/Wasabules/revforge"
repo: "Wasabules/revforge"
license: "MIT"
stars: 10
language: "C++"
created: "2026-11-01"
updated: "2026-12-01"
forks: 2
open_issues: 0
commits_30d: 83
commit_cadence: "daily"
commits_90d: 100
size_kb: 4963
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2131040993642229909"]
fetched_at: "2026-12-28T00:37:18.077115+00:00"
---

# Revforge

## 出来ること

- READMEによると、エンジンの形式・排気量・過給・燃料・バルブ機構・カム・排気系やギアボックスなどを設定し、エンジンと車両のシミュレーションをブラウザーで操作できます。クラッチ操作、エンスト、回転合わせ、走行シナリオ、音源位置の変更、内部機構の2D/3D表示にも対応すると説明されています。音はサンプル再生ではなく、同じモデルの計算からサンプル単位で生成するとREADMEに記載されています。これらの機能・効果は作者による説明で、独立した実機検証結果ではありません。

## 目的・背景

- エンジンや駆動系の設定が車両の挙動と音に反映される、リアルタイムの車両・音響シミュレーションを提供するプロジェクトです。READMEは、依存関係のないC++20コアをWebAssembly経由でブラウザー上で動かす構成と説明しています。

## 依存関係

- ブラウザー版のビルドにはEmscripten（Nodeを含む）、CMake、Ninjaが必要とREADMEに記載されています。

## 実行条件

- README記載のブラウザー版手順は、`scripts/build_wasm.sh`を実行し、`web`ディレクトリで`npm ci`の後に`npm run dev`を実行する方法です。ビルド後は`npm run build && npm run preview`も案内されています。ブラウザー上で試す公式リンクもREADMEに掲載されています。

対応言語: READMEが明記するサイトの言語は英語とフランス語。日本語対応はREADMEから確認できない。（出典: https://github.com/Wasabules/revforge）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Emscripten、CMake、Ninjaを用意します。
2. リポジトリのルートで`scripts/build_wasm.sh`を実行します。
3. `cd web`、`npm ci`、`npm run dev`の順に実行します。
4. 画面でエンジンやギアボックス等を設定し、走行操作と音を確認します。

READMEには、ブラウザーを使わずWAVを書き出すCMake/Ninjaでのビルド例と`revforge-render`の実行例もあります。

## 変更履歴

- 2026-12-28: 初回登録
