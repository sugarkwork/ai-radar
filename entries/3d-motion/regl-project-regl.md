---
name: "regl"
genre: "3d-motion"
url: "https://github.com/regl-project/regl"
repo: "regl-project/regl"
license: "MIT"
stars: 5609
language: "JavaScript"
created: "2016-02-23"
updated: "2026-10-17"
forks: 335
open_issues: 127
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 193103
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・テスト数・カバレッジ等の説明は配布者の記載であり、この確認では独立検証していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:43:21.711331+00:00"
---

# regl

## 出来ること

- WebGLの共有状態を減らし、GPUリソースと描画コマンドを使って描画処理を記述するJavaScriptライブラリ。READMEでは、シェーダー、属性、uniform、頂点数を指定した三角形描画例を示している。

## 目的・背景

- READMEによると、通常のWebGLにある共有状態を減らして、コードの影響範囲を追いやすくし、デバッグを簡単にすることを目指す。配布者は、動的コード生成と部分評価によるオーバーヘッド削減も説明している。

## 依存関係

- READMEでは依存関係なしと説明されている。

## 実行条件

- Node.js環境でnpmから導入する方法と、ブラウザーでstandaloneスクリプトを読み込む方法がREADMEに記載されている。開発時にbrowserifyを使う場合、実行時エラー表示とチェックを有効にするには--debugを指定するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsを用意し、プロジェクトで `npm i -S regl` を実行する。READMEの例に沿って `require('regl')()` で初期化し、`regl({...})` で描画コマンドを定義して実行する。

## 変更履歴

- 2026-12-04: 初回登録
