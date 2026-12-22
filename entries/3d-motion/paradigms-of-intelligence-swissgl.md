---
name: "SwissGL"
genre: "3d-motion"
url: "https://github.com/paradigms-of-intelligence/swissgl"
flags: ["unverified"]
risk_notes: "READMEでは初期段階の実験的なライブラリで、不完全かつ不安定と明記。実機での動作は未検証。"
repo: "paradigms-of-intelligence/swissgl"
stars: 1249
forks: 46
open_issues: 12
size_kb: 1527
language: "JavaScript"
created: "2023-02-06"
updated: "2026-11-25"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134515890444251529"]
fetched_at: "2026-12-21T09:13:29.478583+00:00"
---

# SwissGL

## 出来ること

- WebGL2のGLSLシェーダー、テクスチャ、フレームバッファをJavaScriptから扱う。READMEにはアニメーション付きグラデーションと粒子シミュレーションの例がある。

## 目的・背景

- GPUを使った手続き的な可視化やシミュレーションで、WebGL2の定型コードを減らす設計。

## 依存関係

- READMEでは単独のJavaScriptファイルとして説明されている。

## 実行条件

- WebGL2コンテキストを作成できる環境とHTML canvasを使用する。対応ブラウザのバージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLで swissgl.js を読み込み、canvasを配置する。document.getElementById('c') で取得したcanvasを SwissGL(canvas) に渡す。返された関数に t、Mesh、VP、FP を指定して描画し、requestAnimationFrame で更新する。

## 変更履歴

- 2026-12-22: 初回登録
