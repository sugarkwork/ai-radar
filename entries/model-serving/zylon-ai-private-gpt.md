---
name: "PrivateGPT"
genre: "model-serving"
url: "https://github.com/zylon-ai/private-gpt"
repo: "zylon-ai/private-gpt"
license: "Apache-2.0"
stars: 57692
language: "Python"
created: "2023-05-02"
updated: "2026-12-21"
forks: 7638
open_issues: 54
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 56
size_kb: 226999
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135196877671092659"]
fetched_at: "2026-12-22T06:30:11.292462+00:00"
---

# PrivateGPT

## 出来ること

- READMEによると、PrivateGPTはローカルモデル自体を実行せず、OpenAI互換の推論サーバーに接続するAPIレイヤー。メッセージAPI、ファイル取り込み、引用付き検索とagentic RAG、ツール、MCPコネクター、データベースやCSVへのアクセス、埋め込みとオーケストレーションを提供すると説明されている。対応状況は推論サーバーやモデルに依存する項目がある。

## 目的・背景

- アプリケーションやエージェント向けのバックエンド機能をまとめ、クラウドAPIに依存せずプライベートなAIアプリケーションを構築するためのオープンソースAPIレイヤーとして説明されている。

## 依存関係

- 稼働中のOpenAI互換LLM推論サーバーが必要。埋め込み用サーバーも起動手順に示されている。READMEはOllamaを開始方法の例として挙げている。

## 実行条件

- READMEのQuickstartでは、Python 3.11を指定したuv経由のインストール例がLinuxとWindows向けに記載され、macOS向けにはHomebrewの手順がある。LLMと埋め込み用サーバーの接続先を環境変数OPENAI_API_BASE、OPENAI_EMBEDDING_API_BASEに設定して起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartに従う。1) macOSはHomebrew tap後にprivate-gptをインストール、LinuxとWindowsはuvを導入し、Python 3.11と指定wheelリンクを使ってprivate-gpt[core]をインストールする。2) OllamaなどでLLMと埋め込みモデルを用意してサーバーを起動する。3) OPENAI_API_BASEとOPENAI_EMBEDDING_API_BASEを設定してprivate-gpt serveを実行する。4) README記載のUIを開く。詳細なDockerやモデル設定はREADMEが案内するQuickstart文書を参照。

## 変更履歴

- 2026-12-22: 初回登録
