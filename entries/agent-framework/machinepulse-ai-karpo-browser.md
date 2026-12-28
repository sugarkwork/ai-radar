---
name: "karpo-browser"
genre: "agent-framework"
url: "https://github.com/machinepulse-ai/karpo-browser"
repo: "machinepulse-ai/karpo-browser"
license: "Apache-2.0"
stars: 457
language: "TypeScript"
created: "2026-11-20"
updated: "2026-12-23"
forks: 25
open_issues: 7
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 15
size_kb: 371
archived: false
flags: ["unverified"]
risk_notes: "投稿の「1タスクあたり平均$0.096」と「Browserbaseテストで89%成功」は、提供されたREADMEでは確認できず、評価条件も不明です。README記載の機能説明として扱い、独立検証済みの性能値とは扱いません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/LearnWithSubhan/status/2125232362900582468"]
fetched_at: "2026-12-28T03:31:40.696666+00:00"
---

# karpo-browser

## 出来ること

- ページの状態から番号付き要素を読み取り、System 1の判断モデルがクリック・入力・選択・スクロール等の次の操作を選びます。System 2のエージェントが目標を立て、結果を読み、必要なら手動操作します。MCPサーバー、CLI、型付きTypeScript APIを提供するとREADMEに記載されています。

## 目的・背景

- READMEでは、大規模モデルにクリックごとの判断を任せず、計画・読解・回答を担うSystem 2と、ページ上の次の操作を選ぶSystem 1に分ける設計を説明しています。高速・低コストという効果はREADME上の説明であり、独立した性能測定として確認したものではありません。

## 依存関係

- READMEによると、実行時依存関係はありません。ブラウザー操作にはローカルのChrome/ChromiumまたはDevTools Protocolで接続できる実行中のブラウザーが必要です。System 1にはOpenRouter上の対応モデルまたはSystem Oneプロトコル対応の独自サーバーを使います。

## 実行条件

- Node.js 22.18以降が必要です。Chrome/Chromiumの場所が標準外の場合はCHROME_PATHを設定し、既存ブラウザーには--cdpまたはBROWSER_CDP_URLで接続できます。READMEの例ではSYSTEM1_MODELとSYSTEM1_API_KEYを設定してCLIを実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`npm install -g karpo-browser`でインストールし、`SYSTEM1_MODEL`と`SYSTEM1_API_KEY`を設定して、`karpo-browser run --url <URL> --goal <目標> --value <名前=値>`を実行する方法です。System 1が入力する値は`--value`で渡したものに限られ、目標文だけに書いた値は入力されないと説明されています。

## 変更履歴

- 2026-12-28: 初回登録
