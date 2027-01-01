---
name: "Anki-Connect"
genre: "mcp-server"
url: "https://github.com/FooSoft/anki-connect"
repo: "FooSoft/anki-connect"
license: "unknown"
stars: 2159
language: "Python"
created: "2016-05-21"
updated: "2026-12-28"
forks: 244
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 64
size_kb: 2344
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/0xGky/status/2138624211341979947"]
fetched_at: "2026-12-31T23:32:57.618017+00:00"
---

# Anki-Connect

## 出来ること

- 起動中のAnki Desktopコレクションに対し、ローカルHTTP API経由でノートとカードを検索・作成・更新できる。新規連携にはJSON-RPC 2.0を使うAPI v1が案内されており、既存連携向けのlegacy APIも利用できる。API v1のquick startにはPython・JavaScriptクライアントとメソッド例がある。

## 目的・背景

- Ankiコレクションを外部アプリケーションから操作するためのアドオン。READMEは、API v1を新しい連携に、legacy APIを既存アプリケーションに案内している。

## 依存関係

- Anki Desktop 2.1.15以降が必要。Ankiを起動したままにし、利用対象のプロファイルを開く。メソッドによって利用可能なAnkiの版やスケジューラー条件が異なる。

## 実行条件

- Anki内で Tools → Add-ons → Get Add-ons を開き、コード 2055492159 で導入して再起動する。既定では127.0.0.1:8765で待ち受ける。APIキーは任意設定。Windowsではファイアウォール許可が必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Anki DesktopにAnki-Connectを追加し、再起動して対象プロファイルを開く。2. Ankiを起動したまま、クライアントから設定済みのAPIエンドポイントへJSON-RPCリクエストを送る。3. READMEの例は `decks.list` を呼び出す。新規連携ではAPI v1 quick startとメソッドリファレンスを確認する。

## 変更履歴

- 2027-01-01: 初回登録
