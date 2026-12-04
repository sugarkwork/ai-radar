---
name: "AntiFox"
genre: "agent-framework"
url: "https://github.com/AntiFox-AI/antifox"
repo: "AntiFox-AI/antifox"
flags: ["unverified"]
risk_notes: "READMEの説明にある機能や効果は独立検証していません。実際の対象で利用するには、明示的なテスト許可が必要です。"
stars: 928
forks: 595
open_issues: 7
size_kb: 9178
language: "Go"
created: "2026-10-09"
updated: "2026-11-23"
archived: false
license: "AGPL-3.0"
commits_30d: 16
commits_90d: 22
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/mingzi206/status/2120069131911434539"]
fetched_at: "2026-11-28T00:15:50.605082+00:00"
---

# AntiFox

## 出来ること

- READMEによると、planner・worker・mainagentによる多エージェント構成で、認可済みの対象について偵察、攻撃面の発見、利用検証、脆弱性記録、レポート作成を行います。利用時のリクエストとレスポンスを記録し、脆弱性の再現手順に関連付ける機能、MITM通信記録、HITLによる介入、知識ベース検索、簡体字・繁体字・英語のレポート出力が記載されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- READMEは、脆弱性の発見だけでなく、再現手順や証拠を含むレポートとして届けることを重視すると説明しています。プロジェクトはARTEX v0.1.1から派生したと記載されています。

## 依存関係

- README記載の構成はGoバックエンド、Next.jsフロントエンド、PostgreSQLです。探索にはLLM設定（ANTHROPIC_API_KEYまたはOPENAI_API_KEY）が必要とされ、`.docx`レポート生成にはPython 3とpython-docxが必要です。Dockerイメージにはpython-docxが含まれるとの記載があります。

## 実行条件

- READMEではDocker Compose、対応プラットフォーム向けのリリースバイナリ、ソースからのビルドの3方式を案内しています。ソースビルドの前提はGo 1.24以上、Node 20以上、PostgreSQL、レポート描画用Python 3です。探索にはLLM設定が必要です。READMEは認可済みの対象に限って使用するよう明記しています。

対応言語: UIの対応言語は簡体字・繁体字・英語とREADMEに記載。レポート出力は簡体字・繁体字・英語の3言語に対応すると記載。（出典: https://github.com/AntiFox-AI/antifox）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker手順は、リポジトリから`docker-compose.yml`と`.env.example`を取得し、`.env.example`を`.env`へコピーして`POSTGRES_PASSWORD`を設定後、`docker compose up -d`を実行するものです。起動後はセットアップ画面で管理者パスワードを設定します。

## 変更履歴

- 2026-12-04: 初回登録
