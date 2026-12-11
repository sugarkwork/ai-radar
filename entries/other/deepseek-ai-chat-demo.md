---
name: "DeepSeek chat-demo"
genre: "other"
url: "https://github.com/deepseek-ai/chat-demo"
repo: "deepseek-ai/chat-demo"
license: "MIT"
flags: ["unverified"]
risk_notes: "APIキーはブラウザーのlocalStorageに保存され、会話と元の添付ファイルはIndexedDBに保存されます。メッセージ、添付ファイル、音声機能で扱う内容は設定したAPIサービスへ送信されます。"
stars: 5746
forks: 1416
open_issues: 1
size_kb: 279
language: "TypeScript"
created: "2026-11-12"
updated: "2026-11-24"
archived: false
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/awe0_io/status/2121237183889842673"]
fetched_at: "2026-12-11T14:18:00.509785+00:00"
---

# DeepSeek chat-demo

## 出来ること

- DeepSeek APIを使う静的チャットデモです。会話管理、ストリーミング応答、深い思考、スマート検索、リンク読み取り、出典表示、添付ファイル、音声入力と読み上げ、Markdown・数式・Mermaid表示などを備えるとREADMEに記載されています。

## 目的・背景

- アプリケーション用バックエンドを必要とせず、ブラウザーから設定したAPIサービスへ直接接続するチャットデモです。

## 依存関係

- 開発にはNode.js 22.12以降とpnpmが必要です。既成のアーカイブをローカル利用する場合は、展開してindex.htmlを開き、SettingsでAPIキーを入力します。

## 実行条件

- オンライン版を試すか、Releasesのアーカイブを展開してindex.htmlを開く方法があります。開発時はリポジトリを取得し、pnpm install、pnpm devを実行します。静的サイトのビルドはpnpm buildで、出力先はdist/です。file://からdist/index.htmlを開く場合、ブラウザーがfile://ページでのストレージをサポートし、APIサービスがそのオリジンからのクロスオリジン要求を許可する必要があります。既定のAPI接続先はhttps://api.deepseek.comです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アーカイブを取得して展開し、index.htmlを開きます。初回チャットの前にSettingsでAPIキーを入力します。APIサービスにはAnthropic互換Messages / Files APIなど、READMEに記載された機能への対応が必要です。

## 変更履歴

- 2026-12-11: 初回登録
