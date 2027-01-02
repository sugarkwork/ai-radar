---
name: "LocalLightChat"
genre: "agent-framework"
url: "https://github.com/srware-net/LocalLightChat"
repo: "srware-net/LocalLightChat"
license: "unknown"
stars: 38
language: "PHP"
created: "2026-05-15"
updated: "2026-12-06"
forks: 3
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 58453
archived: false
flags: ["unverified"]
risk_notes: "投稿で案内されたリリースの変更点・配布ファイル・SHA-256チェックサムは、短縮URLの遷移先を確認できていないため未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2129880353758122010"]
fetched_at: "2027-01-02T12:34:20.115937+00:00"
---

# LocalLightChat

## 出来ること

- 公式READMEでは、チャット履歴の全文検索、大きな会話のCompress & Clone、文書・編集可能な成果物の版管理、ファイル添付とチャットのインポート／エクスポートを案内している。RAGはファイルライブラリ、dense・hybrid（vector + BM25）・precise retrieval、任意のrerankingに対応すると説明。ローカル／クラウドモデル、MCPサーバー、ファイルシステム・シェル等を使うエージェント、画像生成・編集、音声文字起こし・音声合成も記載されている。

## 目的・背景

- 軽量なAIチャットUIとして、ローカルモデルやクラウドAPIを使い、会話・文書・RAG・エージェント作業を扱うことを目的としてREADMEで紹介されている。

## 依存関係

- セルフホスト構成の要件としてnginxまたは同等のWebサーバー、PHP 8.x、SQLiteを記載。エージェントとRAG機能には各サービスが別途必要。Dockerの既定構成ではRAGはembedding endpointを設定するまで無効。

## 実行条件

- READMEはWindows、Linux x64、Linux ARM64、macOS向けのポータブルパッケージを案内。Docker利用時はREADME掲載のイメージと起動例がある。セルフホストではwww/の内容をWebサーバーのdocument rootへ配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker Compose／ソース構築のREADME手順は、アプリファイルをdocker/public/へ置き、対応するragdとmcp_serverバイナリをdocker/native/<arch>/へ用意したうえで、docker/で.env.exampleを.envへコピーし、docker compose up -d --buildを実行すること。

## 変更履歴

- 2027-01-02: 初回登録
