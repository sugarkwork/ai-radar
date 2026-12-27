---
name: "WA MCP"
genre: "mcp-server"
url: "https://github.com/tsahospital-beep/wa-mcp"
repo: "tsahospital-beep/wa-mcp"
license: "MIT"
stars: 5
language: "Python"
created: "2026-11-23"
updated: "2026-12-21"
forks: 1
open_issues: 15
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 3669
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは途中で切れており、投稿にあるGoブリッジのビルド手順、config.example.jsonの設定、QRコードでのリンク手順は確認できない。投稿の手順をREADMEで照合できたものとして扱わない。機能の実機動作は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/JordanVossAI/status/2125016685669208085"]
fetched_at: "2026-12-27T18:51:20.531271+00:00"
---

# WA MCP

## 出来ること

- 公式READMEによると、WA MCPはWhatsAppのメッセージを検索・読み取り・送信するためのローカルブリッジとMCPサーバー。チャット履歴、音声メモの文字起こし、画像・スクリーンショットのOCRテキスト、PDF等のファイルテキストを扱う機能が記載されている。`get_my_day`は未対応の依頼、自分が約束した期限、返信待ち、 missed calls、予約送信を一覧する機能として説明されている。送信は既定で無効。これらはREADMEの機能説明であり、実機での動作確認結果ではない。

## 目的・背景

- WhatsAppをMCPクライアントから利用し、チャットや関連情報を検索・確認できるようにするツールとしてREADMEに説明がある。投稿者は、返信文の生成よりも返信待ちや期限の把握が必要な店舗向け用途を紹介している。

## 依存関係

- README記載のバージョン要件はGo 1.26、Python 3.11以上。デモ起動にはuvを使う手順が掲載されている。文字起こし、OCR、任意のAIプロバイダーなどは選択可能なバックエンドとして説明されているが、添付READMEの範囲では全機能に必要な依存関係を確定できない。

## 実行条件

- READMEのバッジにはWindows、macOS、Linux対応とある。スマートフォンなしで試すデモは、uvをインストールして`uvx wa-mcp-server --demo`を実行する方式で、READMEではWA MCP 0.2.1以上が必要とされている。実データを使う連携の詳細条件は、添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デモはREADME記載のとおり、uvを用意して`uvx wa-mcp-server --demo`を起動し、Claude Code、Claude Desktop、Cursor、またはVS CodeのMCP設定に登録する。デモは架空の8チャットを使い、インストール後はオフラインで実行できるとREADMEに記載されている。実WhatsAppアカウントを接続する手順は、添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
