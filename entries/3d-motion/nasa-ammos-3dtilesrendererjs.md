---
name: "3DTilesRendererJS"
genre: "3d-motion"
url: "https://github.com/NASA-AMMOS/3DTilesRendererJS"
repo: "NASA-AMMOS/3DTilesRendererJS"
license: "Apache-2.0"
stars: 2578
language: "JavaScript"
created: "2020-01-30"
updated: "2026-12-15"
forks: 443
open_issues: 104
commits_30d: 41
commit_cadence: "daily"
commits_90d: 83
size_kb: 58240
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122215590672617603"]
fetched_at: "2026-12-21T16:43:46.558346+00:00"
---

# 3DTilesRendererJS

## 出来ること

- 3D Tiles形式のデータをThree.js、Babylon.js、PlayCanvasで描画するJavaScript実装。READMEでは3D Tiles仕様の大部分をサポートすると説明しているが、一部例外がある。

## 目的・背景

- 3D Tilesの読み込みや描画に問題がある場合は、例データとともにIssueを報告するようREADMEが案内している。実装済み機能の範囲はFeature Complete Milestoneを参照する。

## 依存関係

- READMEに記載された導入方法は `npm install 3d-tiles-renderer --save`。各レンダリングエンジンの詳しい設定はREADMEがリンクする個別の利用ガイドを参照。

## 実行条件

- JavaScriptプロジェクトで利用する。Three.js、Babylon.js、PlayCanvas向けのパッケージ入口と利用ガイドがある。READMEは特定のOSやランタイム版の条件を示していない。

対応言語: 表示エンジンはThree.js、Babylon.js、PlayCanvasに対応。利用者が扱える自然言語（例: タイル内メタデータ等）の対応範囲はREADMEに記載がなく不明。（出典: https://github.com/NASA-AMMOS/3DTilesRendererJS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトで `npm install 3d-tiles-renderer --save` を実行する。2. 使用するエンジンに対応するパッケージ（`3d-tiles-renderer/three`、`3d-tiles-renderer/babylonjs`、`3d-tiles-renderer/playcanvas`）の公式利用ガイドに従って初期化する。GoogleまたはCesium Ionの外部タイル例には各サービスのAPIキーが必要とREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
