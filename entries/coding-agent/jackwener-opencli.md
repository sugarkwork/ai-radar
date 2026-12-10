---
name: "OpenCLI"
genre: "coding-agent"
url: "https://github.com/jackwener/OpenCLI"
repo: "jackwener/OpenCLI"
license: "Apache-2.0"
stars: 33058
language: "JavaScript"
created: "2026-03-14"
updated: "2026-12-09"
forks: 3318
open_issues: 372
commits_30d: 29
commit_cadence: "daily"
commits_90d: 100
size_kb: 22170
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/wuyi_ai/status/2130932528609722378"]
fetched_at: "2026-12-10T08:32:27.533644+00:00"
---

# OpenCLI

## 出来ること

- 公式READMEは、OpenCLIをAIエージェント向けのブラウザー自動化CLIと説明しています。ログイン済みChromeを通じてページを移動し、内容を調べ、クリック、入力、抽出、スクリーンショットを行うブラウザー操作機能があります。組み込みアダプターによるサイト別コマンドも提供すると記載されています。

## 目的・背景

- READMEによると、OpenCLIはウェブサイトとブラウザーセッションを人やAIエージェントが使えるインターフェースにすることを目的としています。ブラウザー操作とサイト別アダプターを同じCLIから利用できます。

## 依存関係

- npmでCLIをインストールする場合はNode.js >= 20.18.1が必要です。ブラウザー連携にはBrowser Bridge拡張機能とローカルデーモンを使うとREADMEに記載されています。OpenCLIAppはランタイムを同梱すると説明されています。

## 実行条件

- デスクトップではOpenCLIAppをインストールして初回起動時のセットアップを完了する方法、またはnpmでCLIを導入しBrowser Bridge拡張機能を設定する方法が記載されています。npmの場合の手順は `node --version`、`npm install -g @jackwener/opencli`、拡張機能の導入、`opencli doctor` による確認です。拡張機能はChrome Web Storeから入れるか、GitHub ReleasesのZIPを展開し、Chromeの拡張機能ページでDeveloper modeを有効にしてLoad unpackedを選ぶ方法があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmを使う場合、READMEの手順は次のとおりです。

```bash
node --version
npm install -g @jackwener/opencli
```

Browser Bridge拡張機能を導入してから、設定確認として `opencli doctor` を実行します。READMEには利用例として `opencli list`、`opencli hackernews top --limit 5`、`opencli bilibili hot --limit 5` も掲載されています。

## 変更履歴

- 2026-12-10: 初回登録
