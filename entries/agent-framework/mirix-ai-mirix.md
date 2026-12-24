---
name: "MIRIX"
genre: "agent-framework"
url: "https://github.com/Mirix-AI/MIRIX"
flags: ["unverified"]
risk_notes: "投稿文の「AutoDreamがタスク記録から成功手順や失敗時の回避策を抽出し、再利用可能なスキルを作る」という説明は、確認できたREADMEでは裏付けられません。READMEはproceduralモードによる最近のセッション経験の蒸留を説明していますが、スキルの生成までは明記していません。また、Quick StartのAPI・ダッシュボードURLは提供されたREADME内で省略されており、接続先を確認できません。"
repo: "Mirix-AI/MIRIX"
stars: 3537
forks: 274
open_issues: 45
size_kb: 25700
language: "Python"
created: "2025-04-11"
updated: "2026-12-07"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 34
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123068722336129236"]
fetched_at: "2026-12-24T06:15:02.306496+00:00"
---

# MIRIX

## 出来ること

- 会話などを追加して、Core、Episodic、Semantic、Procedural、Resource、Knowledge Vaultの各メモリを管理し、会話文脈を使って検索できます。READMEには画面活動の記録、テキスト・画像・音声・画面キャプチャの入力、PostgreSQLの全文検索とベクトル類似検索も記載されています。Neo4jによるGraph Memoryは任意機能です。

## 目的・背景

- 個人向けアシスタントのためのメモリシステムとして、複数種類のメモリを専用エージェントで管理する構成をREADMEが説明しています。README掲載の比較結果はプロジェクト側の報告であり、ここでは独立に検証していません。

## 依存関係

- Graph Memoryを使う場合はNeo4j 5.23以降とNeo4jドライバーが必要とREADMEに記載されています。Docker ComposeのgraphプロファイルはNeo4j 5.26とAPOCを起動します。通常構成の完全な依存関係は、提供されたREADME抜粋だけでは確認できません。

## 実行条件

- READMEのQuick StartはDocker Composeでバックエンドとダッシュボードを起動し、ダッシュボードで作成したAPIキーをMIRIX_API_KEYに設定したうえで、Pythonクライアントをリポジトリからpip install -e .で導入する手順です。APIとダッシュボードの接続先は提供されたREADMEで省略されています。Graph Memory利用時はMIRIX_ENABLE_GRAPH_MEMORY=trueとNeo4jのパスワード設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `docker compose up -d --pull always`でバックエンドとダッシュボードを起動します。2. ダッシュボードでAPIキーを作成し、`MIRIX_API_KEY`に設定します。3. リポジトリのクローン内で`pip install -e .`を実行します。4. READMEのPython例のように`MirixClient.create`でクライアントを作成し、`client.add`で会話を登録、`retrieve_with_conversation`で検索します。Auto-Dreamのproceduralモードは、`meta_agent_id`と`last_n_sessions`を指定して呼び出す例が掲載されています。

## 変更履歴

- 2026-12-24: 初回登録
