---
name: "Polygonjs v1"
genre: "3d-motion"
url: "https://github.com/polygonjs/polygonjs"
flags: ["unverified"]
risk_notes: "v1は積極的な開発を終了しており、重大な修正も保証されない。READMEの作成コマンドはバージョンを固定していないため、現在もv1が導入されるかは不明。"
repo: "polygonjs/polygonjs"
stars: 834
forks: 71
open_issues: 11
size_kb: 149468
language: "TypeScript"
created: "2019-12-30"
updated: "2026-08-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:16:26.955625+00:00"
---

# Polygonjs v1

## 出来ること

- READMEによると、ノードを接続してWeb向け3Dシーンを非破壊的に編集できる。GLSLシェーダー、材質、アニメーション、手続き型モデリング、テクスチャ、音声用のノードを備える。APIやプラグインで拡張でき、Three.jsのオブジェクトにもアクセスできる。

## 目的・背景

- Three.jsを基盤とするWeb向け3Dインタラクティブ制作ツール。対象リポジトリはPolygonjs v1。作者は新規プロジェクトにPolygon v2を推奨し、既存v1プロジェクトとnpmパッケージは引き続き利用可能と説明している。

## 依存関係

- READMEはThree.jsを基盤として挙げている。既存npmプロジェクトへの導入パッケージとしてpolygonjs-editorを記載。依存パッケージの必須バージョンはREADMEから確認できない。

## 実行条件

- Web版とローカル版がある。作者は本制作にローカル版を推奨している。READMEにはnpmまたはYarnを使う手順がある。対応OSとNode.jsの最低バージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の新規作成は `npm create polygonjs@latest` または `yarn create polygonjs`。テンプレートを選択する。既存npmプロジェクトでは `npm add polygonjs-editor` の後、`npm run polygonjs-editor` でエディターを起動すると説明されている。v1を使う場合は導入される版を確認する。

## 変更履歴

- 2026-12-25: 初回登録
