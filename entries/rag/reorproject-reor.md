---
name: "Reor"
genre: "rag"
url: "https://github.com/reorproject/reor"
repo: "reorproject/reor"
license: "AGPL-3.0"
stars: 8521
language: "JavaScript"
created: "2023-11-27"
updated: "2025-05-13"
forks: 523
open_issues: 127
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 98281
archived: true
flags: ["unverified"]
risk_notes: "READMEはデータがローカルに保存されると説明していますが、外部送信の有無や通信範囲はREADMEの記載だけでは確認できません。リポジトリはアーカイブ済みで、最終更新日は2025-05-13です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2133007212284944572"]
fetched_at: "2026-12-26T08:01:39.632120+00:00"
---

# Reor

## 出来ること

- READMEによると、ReorはAI対応のデスクトップノートアプリです。ノートを自動で関連付け、ノート内容への質問応答と意味検索を提供します。ノートはローカルに保存され、Markdownエディターで編集できます。

## 目的・背景

- READMEは、思考支援AIを既定でローカルモデル上で動かすことをプロジェクトの仮説として掲げています。ノートをチャンク化して埋め込み、ベクトル類似度で関連ノートを結び、RAGで質問に答える構成を説明しています。

## 依存関係

- READMEはOllama、Transformers.js、LanceDBを基盤技術として挙げています。

## 実行条件

- READMEではmacOS、Linux、Windowsに対応すると記載されています。ソースから開発実行・ビルドする手順にはNode.jsが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、reorproject.orgまたはGitHub Releasesからアプリを取得して通常のアプリとしてインストールします。初回起動時にノート用ディレクトリを選びます。ローカルLLMはSettings → Add New Local LLMからモデル名を入力して追加できます。

## 変更履歴

- 2026-12-26: 初回登録
