---
name: "Aetheris Knowledge Assistant"
genre: "rag"
url: "https://github.com/ibrahimabdulrasaq/Aetheris-Knowledge-Assistant"
repo: "ibrahimabdulrasaq/Aetheris-Knowledge-Assistant"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 1085
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された取り込み成功と評価例は作者の報告で、独立した動作確認ではない。READMEではライセンス、依存関係のバージョン、完全な実行条件を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ademola_980/status/2136907435407245794"]
fetched_at: "2026-12-27T06:29:01.797224+00:00"
---

# Aetheris Knowledge Assistant

## 出来ること

- Google Drive上の社内文書を取り込み、Geminiで埋め込みを生成してPineconeに保存し、n8nのAI Agentからベクトル検索を使って質問に回答するRAGワークフローを構成する。READMEでは架空企業の5文書を対象とし、取り込み実行後に5件が保存されたと作者が報告している。

## 目的・背景

- 架空企業Aetheris Cloud & Analytics Ltd.の文書を知識ベースとして使う社内向けナレッジアシスタントの構築例。文書取り込みパイプラインと、検索結果をAI Agentに渡す retrieval パイプラインから成る。

## 依存関係

- READMEに挙げられている構成要素は、n8n、Pinecone、Google Gemini、Google Drive、HTTP Request、Docker、ngrok。バージョンや各サービスの利用条件は、提示されたREADMEでは確認できない。

## 実行条件

- READMEの例では、Dockerでセルフホストしたn8nをngrok経由で公開し、Google Driveの文書、Gemini API、Pinecone APIを接続する。Pineconeの例はserverless、AWS us-east-1、cosine、次元数3072、インデックス名company-knowledge-base-v2。認証情報の設定手順や必要なバージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pinecone APIで次元数3072、cosineのインデックスを作成する。2. n8nでGoogle Driveの対象フォルダを検索し、文書をダウンロードする。3. Default Data LoaderとRecursive Character Text Splitterを通し、Geminiのmodels/gemini-embedding-001で埋め込みを生成してPineconeへ保存する。4. Pinecone Vector StoreをVector Store Question Answer Toolに接続し、AI Agentから検索できるようにする。これらはREADME記載の構成手順であり、記載された実行結果は作者報告。

## 変更履歴

- 2026-12-27: 初回登録
