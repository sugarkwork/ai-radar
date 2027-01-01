---
name: "glTF Asset Receipt"
genre: "3d-motion"
url: "https://github.com/itsdways/gltf-asset-receipt"
repo: "itsdways/gltf-asset-receipt"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 14
archived: false
flags: ["unverified"]
risk_notes: "GLB専用で、上限32 MiB。完全な3D QAや対象エンジンでの再生確認、来歴・ライセンス検査は行わない。並行してアセットが変更される場合や敵対的な書き込み可能ディレクトリに対する保証もない。README記載の内容を独立実測したものではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:53:47.970089+00:00"
---

# glTF Asset Receipt

## 出来ること

- 公式Khronos glTF ValidatorによるGLB検証、実ファイルのSHA-256記録、指定したアニメーションクリップ名の検査、機械可読な検証レシートの新規作成と検証を行う。失敗時は終了コード1、入力・I/O・検証レシート等の問題は終了コード2となり、アセットを受け入れない設計。

## 目的・背景

- AI支援3D開発で、無効・不足したアセットや検証レポートの失敗を見逃してゲームへ混入させるリスクを減らすための受け入れゲート。READMEは、上流ValidatorのネイティブCLIでレポート書き込み失敗が終了コード0を隠す問題の報告を背景として挙げる一方、このツールは上流CLIを修正せず、上流検証の代替でもないと説明している。

## 依存関係

- Node.js 20以上。npm依存は公式Apache-2.0の`gltf-validator`パッケージ。

## 実行条件

- ローカルファイルシステムでハードリンクをサポートする必要がある。入力は自己完結型glTF 2.0 GLBのみ、最大32 MiB。外部バッファ・画像URIは拒否し、Validatorのリソースコールバックは外部パスを読まずネットワーク要求もしない。埋め込みdata URIは許可される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `npm ci --ignore-scripts`、`npm test`、`npm run examples`の後、`node src/cli.mjs check examples/generated/valid.glb --receipt valid.report.json --require-clip Drift`、続けて`node src/cli.mjs verify examples/generated/valid.glb --receipt valid.report.json --require-clip Drift`を実行する。既存のレシート先は上書きされないため、新しい出力パスを使う。

## 変更履歴

- 2027-01-01: 初回登録
