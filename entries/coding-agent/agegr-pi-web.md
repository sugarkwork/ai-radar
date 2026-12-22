---
name: "Pi Web"
genre: "coding-agent"
url: "https://github.com/agegr/pi-web"
repo: "agegr/pi-web"
license: "MIT"
stars: 8799
language: "TypeScript"
created: "2026-03-22"
updated: "2026-12-22"
forks: 1364
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13105
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・実行手順を掲載。実機での動作と再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122585580005441725"]
fetched_at: "2026-12-22T16:16:27.105561+00:00"
---

# Pi Web

## 出来ること

- Pi のローカル設定・セッションファイルを共有するブラウザーUI。プロジェクトごとの会話の閲覧・再開・分岐、コンテキスト使用量や費用の表示、ファイル閲覧・アップロード、Git差分やworktreeの確認、モデル・プラグインパッケージ・スキルの設定ができるとREADMEに記載。UIは英語、簡体字・繁体字中国語、韓国語、ロシア語、アラビア語に対応。

## 目的・背景

- Pi coding agentの会話やプロジェクトをブラウザーから扱うためのローカルUI。Piと同じ設定・セッションを使う。

## 依存関係

- npm経由で使う場合、Node.js 22.19.0以降。

## 実行条件

- npm経由ではNode.js 22.19.0以降が必要。既定ではローカルホストのポート30141にバインドする。リモートアクセスでは長いランダムパスワードを設定するようREADMEが案内し、インターネット越しではHTTPSをリバースプロキシ経由で使うかVPNを使うよう説明している。

対応言語: UI: English, Simplified Chinese, Traditional Chinese, Korean, Russian, Arabic.（出典: https://github.com/agegr/pi-web）
日本語対応: READMEに列挙されたUI対応言語に日本語は含まれていない。日本語UIの対応は確認できない。（出典: https://github.com/agegr/pi-web）

## 最短手順

- Node.jsのバージョンを `node --version` で確認し、`npx @agegr/pi-web@latest` を実行する。グローバルインストールの場合は `npm install -g @agegr/pi-web@latest` の後に `pi-web` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
