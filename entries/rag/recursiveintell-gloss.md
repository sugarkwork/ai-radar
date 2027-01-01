---
name: "Gloss"
genre: "rag"
url: "https://github.com/RecursiveIntell/Gloss"
flags: ["unverified"]
risk_notes: "READMEでは、タグ付きバイナリリリース、インストール済みワークフロー、Linux以外の動作保証は確認されていません。プロバイダー／モデルの実行確認は限定的で、記載された機能すべての実機確認を意味しません。"
repo: "RecursiveIntell/Gloss"
stars: 59
forks: 0
open_issues: 0
size_kb: 171653
language: "Rust"
created: "2026-02-16"
updated: "2026-12-31"
archived: false
license: "AGPL-3.0"
commits_30d: 49
commits_90d: 57
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137776635214491943"]
fetched_at: "2027-01-01T08:36:30.582686+00:00"
---

# Gloss

## 出来ること

- 公式READMEによると、Glossはソースに基づく調査とチャットのためのローカル優先デスクトップノートブックです。ノートブックごとにソース、会話、メモを管理し、検索対象を `all`、`selected`、`none` から指定できます。ローカルのFTS/BM25検索と密ベクトル検索、明示的に設定したローカルまたはリモートのプロバイダーパス、ソース範囲に紐づく構造化Studio出力がREADMEに挙げられています。これらはソースに実装された経路の説明であり、すべての機能や構成の実行確認を示すものではありません。

## 目的・背景

- ソースを取り込んでモデル応答に至る流れを確認しやすくする、デスクトップ型のローカルノートブックとして紹介されています。ホスト型Glossサービスや同期サービスではなく、回答の検証に代わるものでもないとREADMEに明記されています。

## 依存関係

- README記載の検証用開発環境はNode.js 22、npm、リポジトリ指定のRust 1.98.1（rustfmt、clippyを含む）、Tauri 2向けLinux開発ライブラリです。対話型のモデル利用にはプロバイダーの設定が必要です。

## 実行条件

- READMEはLinux x86_64を保守対象の開発・ビルド環境としています。開発用起動例は `npm run tauri:dev:release` です。READMEによれば、リポジトリは現在ソース配布で、タグ付きのエンドユーザー向けバイナリリリースはありません。Linux以外のプラットフォームについて、このスナップショットにはCI、パッケージング、実行時の証拠がないと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、前提ツールとTauri 2向けLinux開発ライブラリを用意し、`git clone https://github.com/RecursiveIntell/Gloss.git`、`cd Gloss`、`npm ci` を実行する流れです。検証は `npm run verify`、デスクトップ開発起動は `npm run tauri:dev:release` とされています。検証コマンドの成功は記載されたソース・ビルド・依存関係ゲートの範囲に限られ、インストール済み製品や全プロバイダー構成の動作を保証しません。

## 変更履歴

- 2027-01-01: 初回登録
