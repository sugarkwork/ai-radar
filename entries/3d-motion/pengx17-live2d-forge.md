---
name: "Live2D Forge"
genre: "3d-motion"
url: "https://github.com/pengx17/live2d-forge"
repo: "pengx17/live2d-forge"
license: "MIT"
stars: 508
language: "JavaScript"
created: "2026-12-02"
updated: "2026-12-17"
forks: 50
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 54918
archived: false
flags: []
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2132994113536495944"]
fetched_at: "2026-12-17T05:27:03.724725+00:00"
---

# Live2D Forge

## 出来ること

- READMEによると、キャラクター画像1枚からK2D2形式のWebGPU Live2Dアバターを作成する。画像の前処理、レイヤー生成、バンドルのコンパイル、7項目の検証、WebGPUステージでの確認・公開に対応する。

## 目的・背景

- READMEは、エージェントによる画像レイヤー分解や視覚レビューと、決定的な画像処理・パッキング・リギング・検証・静的公開を組み合わせる構成として説明している。

## 依存関係

- Pionツールチェーンを使用し、READMEでは`toolchain.toml`でリビジョンを固定するとしている。Node.js 22以降はキャプチャ用スクリプトとローカルプレビューに任意で必要。

## 実行条件

- README記載のビルド手順は`pionc build --release --locked -o live2d-forge`。生成した実行ファイルに`./live2d-forge --help`を渡す例がある。ブラウザステージはネイティブES modulesとWebGPUを使用し、バンドラーやPythonランタイムは不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pionc build --release --locked -o live2d-forge`でビルドする。2. PNG/JPG画像を`live2d-forge prep <input> -o <rgba.png>`で前処理する。3. READMEが手順と`layer_ir.json`スキーマの所在として示す`SKILL.md`に従ってレイヤーを用意し、`gen`で画像生成、`pack`でK2D2バンドルを作る。4. `verify`で検証し、`site serve`または`site deploy`でステージを確認・公開する。

## 変更履歴

- 2026-12-17: 初回登録
