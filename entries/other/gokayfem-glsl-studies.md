---
name: "GLSL Studies"
genre: "other"
url: "https://github.com/gokayfem/glsl-studies"
repo: "gokayfem/glsl-studies"
license: "MIT"
stars: 1299
language: "GLSL"
created: "2026-11-27"
updated: "2026-11-30"
forks: 130
open_issues: 0
commits_30d: 77
commit_cadence: "daily"
commits_90d: 77
size_kb: 115851
archived: false
flags: []
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
risk_notes: ""
sources: ["https://x.com/TiagerBao/status/2129098441217511824"]
fetched_at: "2026-12-06T13:58:22.467736+00:00"
---

# GLSL Studies

## 出来ること

- GLSL ES 3.00とWebGL2向けの454件のプロシージャルグラフィックス事例を収録。公式READMEでは、各コレクションのシェーダーソースと描画プレビューが案内されている。

## 目的・背景

- 公式READMEは、素材・地形・ボリューム・VFXなど複数分野のシェーダー事例をまとめ、ソースを既存プロジェクトへ組み込む方法を示している。

## 依存関係

- GLSL ES 3.00とWebGL2を前提とする。関数モジュール形式のコレクションでは、共通GLSLファイルなどの指定依存ファイルを選択したモジュールに追加する。

## 実行条件

- 単体シェーダーはWebGL2で全画面三角形を描画し、対象ファイルをフラグメントシェーダーとして使う。描画バッファーの幅・高さをuResolutionに設定する。アニメーション対象では経過秒数をuTimeに渡す。コレクション固有の設定はシェーダーヘッダー等を参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 単体シェーダーを選び、WebGL2の頂点シェーダーで全画面三角形を描画し、選んだファイルをフラグメントシェーダーに設定する。uResolutionに描画バッファーのピクセル寸法を渡す。最初の描画には、デフォルトカメラを備えたleafまたはterrainの例を選ぶ。

## 変更履歴

- 2026-12-06: 初回登録
