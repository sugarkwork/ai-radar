---
name: "StandRig"
genre: "3d-motion"
url: "https://github.com/sayaka-aiart/StandRig"
repo: "sayaka-aiart/StandRig"
flags: ["unverified"]
risk_notes: "投稿にある「モデリング速度が2倍以上」「大規模QAが2倍以上高速化」という効果は、確認したREADMEでは裏付けられていないため未確認。"
stars: 297
forks: 38
open_issues: 1
size_kb: 2223
language: "TypeScript"
created: "2026-09-09"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 54
commits_90d: 74
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/sayaka_aiart/status/2134176030479012276"]
fetched_at: "2026-12-20T08:33:03.833105+00:00"
---

# StandRig

## 出来ること

- 公式READMEによると、パーツ分け済みPSDを読み込み、MCPまたはHTTP APIからメッシュ・デフォーマー・キーフォームを編集し、数値パラメータで動かせる。汎用3Dヘッドから左右40°・上下30°の25姿勢をアートメッシュへ転送する機能、身体Xの9姿勢生成、3D骨格とIKによる変形、陰影・物理演算・ワープの設定、ブラウザ再生などが記載されている。PSDを読み込むだけで動きが完成するわけではなく、動きの設定と表示確認が必要。自動パーツ分けやカメラ追跡は本体に含まれない。

## 目的・背景

- パーツ分け済みイラストの2Dモデリングと再生を行うツール。READMEには、MCP対応AIクライアントから編集できるモデリングコアと、組み込み可能な再生ランタイムと説明されている。

## 依存関係

- README記載の最初の起動手順では Node.js 22.12以上の22系、または24以上とブラウザが必要。初回インストールにはインターネット接続が必要。AI操作にはstdio MCP対応のAIクライアントを別途用意する。

## 実行条件

- READMEでは確認済み環境をWindows / Node.js 24としている。Windowsでは `start-modeling-tools.cmd` を実行するか、ターミナルで `npm ci`、`npm run build`、`npm start` を順に実行する。起動後に表示されたローカルURLをブラウザで開く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリをCloneするかZIPを展開し、`README.md`、`package.json`、`start-modeling-tools.cmd` があるフォルダで起動する。ブラウザで「サンプルを試す」を押し、「再生画面を開く」からスライダーを操作して基本動作を確認できる。PSDから頭部XYを作る場合は「汎用3Dヘッドで頭部XYを作る」を開き、顔ベースと髪の範囲を選んで「原画に合わせる」、調整後に「25姿勢のXYを生成」を実行し、必要に応じて画像込み `.srig` を書き出す。

## 変更履歴

- 2026-12-20: 初回登録
