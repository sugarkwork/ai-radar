---
name: "QwenPaw"
genre: "agent-framework"
url: "https://github.com/agentscope-ai/QwenPaw"
repo: "agentscope-ai/QwenPaw"
license: "Apache-2.0"
stars: 38790
language: "Python"
created: "2026-02-24"
updated: "2026-12-28"
forks: 3390
open_issues: 1312
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 175173
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果はプロジェクト作者の説明であり、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Mr_Buzzoni/status/2137487722646302866"]
fetched_at: "2026-12-28T11:12:17.952219+00:00"
---

# QwenPaw

## 出来ること

- READMEでは、QwenPawをローカルまたはクラウドに配置でき、Skills・Pluginsで機能を拡張し、DingTalk、Lark、WeChat、Discord、Telegram、iMessage、QQなどのチャネルに接続できると説明している。定期タスク、コードの読み書き・レビュー・テスト、文書処理、情報収集、複数チャネルへの通知などの用途も挙げている。

## 目的・背景

- READMEは「個人向けAIアシスタント」と位置づけ、会話やリソースを検索・編集可能なMarkdownメモリにする三層メモリ、ローカルモデル実行、マルチエージェント、統合ファイルワークスペース、拡張可能なPlugin構成を特徴として挙げている。これらはREADMEに記された作者側の説明。

## 依存関係

- READMEのpip手順ではPython 3.11以上、3.14未満が必要。スクリプトインストールはuv、Python環境、依存関係、Node.js、フロントエンド資産を導入すると記載されている。

## 実行条件

- READMEのpip手順は `pip install qwenpaw`、`qwenpaw init --defaults`、`qwenpaw app`。起動後にブラウザーのConsoleでモデルを設定する。READMEにはQwenPaw-Flashのローカル実行はAPIキー不要・クラウド依存なしとある一方、クラウドプロバイダーも利用できるとしている。

対応言語: READMEには英語・中国語・日本語・ロシア語のREADMEへのリンクがある。機能上の入出力対応言語はこの記載だけでは確認できない。（出典: https://github.com/agentscope-ai/QwenPaw）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上、3.14未満の環境で `pip install qwenpaw` を実行し、続けて `qwenpaw init --defaults`、`qwenpaw app` を実行する。ブラウザーでConsoleを開いてモデルを設定する。

## 変更履歴

- 2026-12-28: 初回登録
