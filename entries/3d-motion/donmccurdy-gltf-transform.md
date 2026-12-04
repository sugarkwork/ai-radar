---
name: "glTF Transform"
genre: "3d-motion"
url: "https://github.com/donmccurdy/glTF-Transform"
repo: "donmccurdy/glTF-Transform"
license: "MIT"
stars: 2116
language: "TypeScript"
created: "2018-09-21"
updated: "2026-11-30"
forks: 237
open_issues: 87
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 25536
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120476632448475165"]
fetched_at: "2026-12-02T20:24:30.370570+00:00"
---

# glTF Transform

## 出来ること

- glTF 2.0形式の3Dモデルを読み込み、編集し、書き出すJavaScript/TypeScript SDK。CLIではモデルの最適化、メッシュ圧縮、テクスチャのリサイズ・圧縮などを実行できる。APIではアニメーションの再サンプリング、未使用データや重複データの除去、独自変換の適用もできる。

## 目的・背景

- 3Dモデリングツールが得意とする芸術的な編集ではなく、モデルの低レベルな詳細を再現可能な形で制御するためのSDK。バンドル、分割、最適化、一般的な問題の修正、プログラムによるモデル生成、glTF拡張の開発に使えるとREADMEは説明している。

## 依存関係

- 基本のスクリプト利用では `@gltf-transform/core`、`@gltf-transform/extensions`、`@gltf-transform/functions` をインストールする。Dracoの読み書きには `draco3dgltf` のデコーダー／エンコーダーを依存関係として登録する例がある。テクスチャ圧縮の例ではNode.js限定で `sharp` を使う。CLIは `@gltf-transform/cli` とNode.js LTSを使用する。

## 実行条件

- コアSDKはWebとNode.jsに対応し、NodeIO・WebIO・DenoIOの各I/Oユーティリティが案内されている。CLIはNode.js LTS対応。画像形式や圧縮機能によって必要な依存パッケージが異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの場合は `npm install --global @gltf-transform/cli` で導入し、`gltf-transform --help` でコマンドを確認する。最適化例は `gltf-transform optimize input.glb output.glb --texture-compress webp`。APIでは必要なパッケージをnpmで導入し、NodeIO等でDocumentを読み込み、変換を適用して書き出す。

## 変更履歴

- 2026-12-04: 初回登録
