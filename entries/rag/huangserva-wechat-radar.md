---
name: "WeChat Radar"
genre: "rag"
url: "https://github.com/huangserva/wechat-radar"
repo: "huangserva/wechat-radar"
stars: 200
forks: 38
open_issues: 1
size_kb: 2683
language: "TypeScript"
created: "2026-05-26"
updated: "2026-11-28"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/ruyi3699/status/2121265329527464004"]
fetched_at: "2026-12-11T20:23:11.047093+00:00"
---

# WeChat Radar

## 出来ること

- READMEによると、ローカルのWeChatグループ・個人チャット記録を、情報ダッシュボード、話題レーダー、リンク情報庫、承諾事項追跡、知識庫として整理できます。SQLite FTS5による全文検索や、任意のOpenAI互換LLMを使った分析機能も説明されています。READMEは70万件超のメッセージ量を想定した設計と述べていますが、処理性能の独立測定は確認できていません。

## 目的・背景

- ローカルにあるWeChatチャット記録から、話題・リンク・タスクや知識を見つけやすくするツールです。READMEではデータと索引をローカルディスクに保存し、クラウドホストサービスに依存しない構成と説明しています。外部LLM分析は任意で、メッセージ送信前に明示確認が必要とされています。

## 依存関係

- README記載の環境要件はNode.js 20以上、pnpm 9以上です。インストール手順にはpnpm installとpnpm rebuild better-sqlite3が含まれます。

## 実行条件

- READMEのクイックスタートは、リポジトリをcloneし、依存関係をインストールして環境設定を行い、pnpm devで起動する手順です。実データを使わずに試す場合は、デモデータを生成してWECHAT_RADAR_DEMO=1とWECHAT_RADAR_DATA_DIRを指定して起動する例が掲載されています。実際のWeChatデータの取り込み方法や、各環境での動作はここでは独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のデモ手順は、リポジトリをcloneしてwechat-radarディレクトリに移動し、pnpm install、pnpm rebuild better-sqlite3、.env.exampleを.env.localへコピーした後、WECHAT_RADAR_DATA_DIR=/tmp/wechat-radar-demo pnpm run demo:seedを実行します。続けてWECHAT_RADAR_DEMO=1 WECHAT_RADAR_DATA_DIR=/tmp/wechat-radar-demo pnpm devで起動します。READMEではデモデータは実際のWeChatディレクトリに触れないと説明しています。

## 変更履歴

- 2026-12-11: 初回登録
