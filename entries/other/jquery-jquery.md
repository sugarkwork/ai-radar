---
name: "jQuery"
genre: "other"
url: "https://github.com/jquery/jquery"
repo: "jquery/jquery"
license: "MIT"
stars: 60188
language: "JavaScript"
created: "2009-04-03"
updated: "2026-12-07"
forks: 20616
open_issues: 103
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 19
size_kb: 36857
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123212253692387502"]
fetched_at: "2026-12-24T13:30:57.347826+00:00"
---

# jQuery

## 出来ること

- 公式READMEには、jQueryの通常ビルドと全バリアントのビルド、必要なモジュールだけを含めるカスタムビルドの手順があります。ビルド成果物には通常版・minified版・source mapが含まれ、全バリアントのビルドではESM版なども生成できます。

## 目的・背景

- 必要なモジュールを選んでカスタムビルドを作成できます。READMEでは、`--include`を使うと既定のモジュールを外し、指定したものだけでビルドすると説明されています。

## 依存関係

- ビルドには最新のNode.js/npmとgit 1.7以降が必要とREADMEに記載されています。これより古いバージョンは動作する可能性があるものの、サポート対象外です。

## 実行条件

- README記載の手順は、リポジトリをcloneし、プロジェクトディレクトリで`npm install`、続けて`npm run build`を実行します。全バリアントの生成には`npm run build:all`を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして`cd jquery`、`npm install`、`npm run build`の順に実行します。全バリアントを生成する場合は`npm run build:all`を実行します。ビルドオプション一覧は`npm run build -- --help`で確認できます。

## 変更履歴

- 2026-12-24: 初回登録
