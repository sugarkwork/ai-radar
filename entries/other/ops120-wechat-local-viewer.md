---
name: "WeChat Local Viewer"
genre: "other"
url: "https://github.com/ops120/wechat-local-viewer"
flags: ["unverified"]
risk_notes: "64万件の表示や検索速度に関する記述はREADME内でも実測時間が未計測とされており、独立検証されていません。ツールは復号機能を含まず、利用者が準備したデータを必要とします。"
repo: "ops120/wechat-local-viewer"
stars: 437
forks: 197
open_issues: 1
size_kb: 142
language: "Python"
created: "2026-09-07"
updated: "2026-10-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2123338740886094146"]
fetched_at: "2026-12-25T00:00:22.471779+00:00"
---

# WeChat Local Viewer

## 出来ること

- ローカルに用意した微信チャットデータを、会話・メッセージの閲覧、全文検索、CSV/JSON形式での連絡先エクスポートに利用できます。任意設定でOpenAI互換LLMに接続し、チャットの要約や質問応答を行う機能もREADMEに記載されています。

## 目的・背景

- READMEによると、このプロジェクトは利用者が自分で準備した微信チャットデータをローカルで閲覧するためのツールです。READMEは、データの鍵抽出やデータベース復号のツール・コードを含まないと明記しています。

## 依存関係

- README記載の環境要件はPython 3.10以上、Node.js 22以上です。手動起動ではバックエンドのrequirements.txtをpipで導入し、フロントエンドのnpm依存関係をインストールします。LLM機能の利用時は、利用者が設定したLLMサービスへの接続が必要です。

## 実行条件

- README記載の対応OSはWindows 10/11です。ユーザー自身が用意したチャットデータをdecrypted/または.decrypted/に置き、start.batを起動します。既定ポートはバックエンド18787、フロントエンド15713です。LLM APIキーはブラウザーのlocalStorageに保存され、問答リクエスト時にバックエンドへ送られるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 利用者が準備したチャットデータを、リポジトリ直下のdecrypted/または.decrypted/に配置します。2. Windowsでstart.batを起動します。LLM機能を使う場合は、画面の設定でBase URL、API Key、Modelを指定します。

## 変更履歴

- 2026-12-25: 初回登録
