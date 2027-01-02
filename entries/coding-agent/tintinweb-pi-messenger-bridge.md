---
name: "pi-messenger-bridge"
genre: "coding-agent"
url: "https://github.com/tintinweb/pi-messenger-bridge"
repo: "tintinweb/pi-messenger-bridge"
license: "MIT"
stars: 82
language: "TypeScript"
created: "2026-02-11"
updated: "2026-05-09"
forks: 32
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3371
archived: false
flags: ["unverified"]
risk_notes: "READMEには必要なPiおよび実行環境のバージョン、依存パッケージの一覧が記載されていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138893061803364619"]
fetched_at: "2027-01-02T07:37:23.733494+00:00"
---

# pi-messenger-bridge

## 出来ること

- Pi coding agentをTelegram、WhatsApp、Slack、Discord、Matrixに接続し、メッセンジャーからリモート操作できます。6桁コードによる新規ユーザー認証、複数ターンの会話、ツール呼び出しの表示、接続状態ウィジェット、管理コマンドを備えるとREADMEに記載されています。

## 目的・背景

- 作者は、一般的なメッセンジャー経由でリモートユーザーがPi coding agentを利用できるブリッジとして説明しています。

## 依存関係

- Piへの拡張として導入します。READMEは `pi install npm:pi-messenger-bridge` を案内しています。Piや実行環境の必要バージョン、依存パッケージの一覧はREADMEに記載されていません。

## 実行条件

- 各サービスの接続設定が必要です。TelegramはBotFatherで取得したトークン、WhatsAppはQRコードでの端末リンク、SlackはSocket Modeとbot/app両トークン、DiscordはbotトークンとMessage Content Intent、Matrixはhomeserverとaccess tokenを使います。MatrixのE2EEは既定で有効で、暗号化ルームの利用には別クライアントでのデバイス検証が必要とREADMEに記載されています。PiおよびOSのバージョン要件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-messenger-bridge` で導入します。2. Pi上で `/msg-bridge configure <platform> ...` を使うか、README記載の環境変数で各トランスポートを設定します。3. `/msg-bridge connect` で接続します。4. 初回利用者に表示される6桁チャレンジコードをPiの端末で確認し、利用者に共有して認証します。

## 変更履歴

- 2027-01-02: 初回登録
