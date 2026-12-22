---
name: "Orgo Teammates"
genre: "agent-framework"
url: "https://github.com/nickvasilescu/orgo-teammates"
flags: ["unverified"]
risk_notes: "READMEによれば実験段階で、専門的なセキュリティ監査は未実施。Bot間でVMを共有し、ブラウザやシェル経由の全操作が承認対象になるわけではない。外部サービスの利用料金が発生する場合がある。会議対応は計画段階。"
repo: "nickvasilescu/orgo-teammates"
stars: 325
forks: 152
open_issues: 8
size_kb: 558
language: "TypeScript"
created: "2026-11-09"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Alexvx_nft/status/2122032189386985827"]
fetched_at: "2026-12-21T12:40:36.075806+00:00"
---

# Orgo Teammates

## 出来ること

- READMEによれば、役割や記憶を持つBotを作成し、タスクの委任、定期実行、アプリ連携、音声対話を利用できる。Orgo経由のLinuxデスクトップを監視・操作できる。Composioの書き込み操作は承認待ちになる。

## 目的・背景

- Grokの公開API、Orgo、Composioを組み合わせたセルフホスト型AIチーム環境。旧名称はgrokbot-clone。xAIとは独立した非公式プロジェクト。

## 依存関係

- Node.js 22.22以上、npm、Git。Grok用のXAI_API_KEY、Composio用のCOMPOSIO_API_KEY、Orgo用のORGO_API_KEYとORGO_WORKSPACE_IDが必要。セッション署名用にSESSION_SECRETを設定する。

## 実行条件

- ローカルSQLiteに会話・設定・状態を保存する。開発時はAPIとフロントエンドを別ターミナルで起動する。プロバイダー側の課金に注意し、外部公開時は認証とHTTPSを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、npm ciを実行。2. .env.exampleを.envにコピーし、各キーとワークスペースIDを設定。openssl rand -hex 32でSESSION_SECRETを生成。3. npm run dev -w serverとnpm run dev -w webを別々に実行。4. localhost:5173を開き、Googleまたはローカル開発用ログインで利用する。

## 変更履歴

- 2026-12-22: 初回登録
