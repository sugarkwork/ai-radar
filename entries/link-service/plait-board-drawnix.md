---
name: "Drawnix"
genre: "link-service"
url: "https://github.com/plait-board/drawnix"
repo: "plait-board/drawnix"
license: "MIT"
stars: 15187
language: "TypeScript"
created: "2024-06-04"
updated: "2026-12-09"
forks: 1338
open_issues: 42
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2150
archived: false
flags: ["unverified"]
risk_notes: "READMEから公開サービスのURLや現在の稼働状況は確認できない。投稿の「ブラウザで直接利用」「インストール不要」は独立確認できていない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/bkdgiffug/status/2122103602839994519"]
fetched_at: "2026-12-20T01:12:39.741809+00:00"
---

# Drawnix

## 出来ること

- 公式READMEは、マインドマップ、フローチャート、自由描画、画像挿入、無限キャンバス、PNG・JSON（.drawnix）へのエクスポート、ブラウザーキャッシュへの自動保存を機能として挙げています。Mermaid構文からフローチャートを生成し、Markdownテキストからマインドマップを作成できるとも記載されています。これらはREADME上の説明で、個別の動作は独立検証していません。

## 目的・背景

- READMEでは、Drawnixをマインドマップ、フローチャート、自由描画をまとめたオープンソースの白板ツール（SaaS）と説明しています。基盤にPlaitを使い、プラグイン構成を採用しているとしています。

## 依存関係

- READMEに記載された主要依存先は、描画フレームワークのPlait、リッチテキスト編集フレームワークのSlate、ポップアップ基盤のFloating UIです。

## 実行条件

- READMEの開発手順は `npm install` の後に `npm run start` を実行するものです。Docker利用例として `docker pull pubuzhixing/drawnix:latest` も記載されています。必要なNode.js等のバージョンやDockerイメージの実行手順は、提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発する場合は、公式リポジトリを取得したうえでREADME記載の `npm install`、続いて `npm run start` を実行します。READMEはDockerイメージの取得コマンドも示していますが、起動コマンドや公開ポートは記載されていません。

## 変更履歴

- 2026-12-20: 初回登録
