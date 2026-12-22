---
name: "Pi Web"
genre: "coding-agent"
url: "https://github.com/zhudatou630/pi-web"
repo: "zhudatou630/pi-web"
stars: 5
forks: 2
open_issues: 3
size_kb: 93628
language: "TypeScript"
created: "2026-07-01"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134544417801273831"]
fetched_at: "2026-12-21T07:41:06.247769+00:00"
---

# Pi Web

## 出来ること

- Piの会話をブラウザーとCLIで引き継げる。複数タブ、分割表示、Git差分、ファイル編集、内蔵ターミナル、子エージェント、定時タスク、使用量の表示を提供するとREADMEは説明している。

## 目的・背景

- ローカルのPi設定と会話ファイルを共有するブラウザー作業画面。agegr/pi-webからfork後、独立して開発されている。

## 依存関係

- Node.js 22.19.0以上。npmまたはGitから導入する。既存の ~/.pi/agent 設定を読み込む。

## 実行条件

- ローカルでサービスを起動する。LAN公開時はREADMEがアクセスパスワードの設定を推奨している。Git版は手動更新が必要。MITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsの要件を満たした環境で `npm install -g @calmabacus/pi-web` を実行し、`pi-web` で起動する。Git版はリポジトリをcloneし、`npm install`、`npm run build`、`npm start` の順に実行する。

## 変更履歴

- 2026-12-22: 初回登録
