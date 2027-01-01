---
name: "LangChain-Chatchat"
genre: "rag"
url: "https://github.com/chatchat-space/Langchain-Chatchat"
flags: ["unverified"]
risk_notes: "添付READMEの確認範囲にはインストール手順の具体的なコマンドが含まれていません。READMEが挙げる機能・対応モデルはプロジェクトの説明であり、個別環境での動作や効果を独立に確認したものではありません。"
repo: "chatchat-space/Langchain-Chatchat"
stars: 38709
forks: 6235
open_issues: 23
size_kb: 144496
language: "Python"
created: "2023-03-31"
updated: "2025-11-10"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/signara_si/status/2138495440995885410"]
fetched_at: "2027-01-01T21:53:11.072341+00:00"
---

# LangChain-Chatchat

## 出来ること

- 公式READMEによると、ローカル知識ベースとの対話、Agentによるツール呼び出し、ファイル・データベース・検索エンジンとの対話、画像対話などを提供します。モデルはローカルの推論フレームワーク経由で接続でき、OpenAI GPT APIにも対応すると説明されています。

## 目的・背景

- 中国語の利用場面とオープンソースモデルを意識し、オフラインで動かせる知識ベース質問応答を目指すプロジェクトです。READMEでは、文書の読み込み・分割・ベクトル化、質問との類似検索、検索結果を文脈に加えたLLM回答生成という流れを説明しています。READMEは、本プロジェクト自体に微調整や学習工程は含まれないとしています。

## 依存関係

- READMEではLangChainの考え方に基づく実装と説明され、FastAPIによるAPI、StreamlitによるWebUIが挙げられています。ローカルモデル接続先としてXinference、LocalAI、Ollama、FastChatが記載されています。

## 実行条件

- READMEでは、ローカルモデルを使う場合は利用者がモデル推論フレームワークを起動し、設定を変更して接続すると説明しています。オープンソースモデルを使ったオフラインのプライベート展開と、OpenAI GPT APIの利用が記載されています。具体的な必要スペックや導入コマンドは、添付されたREADME本文の確認範囲では分かりません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの目次にはpip、ソース、Dockerによる導入案内がありますが、確認できた本文には手順の具体的なコマンドがありません。ここではREADMEに記載された導入方式の存在までを案内します。

## 変更履歴

- 2027-01-01: 初回登録
