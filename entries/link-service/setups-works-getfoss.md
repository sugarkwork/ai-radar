---
name: "GetFoss"
genre: "link-service"
url: "https://github.com/Setups-Works/getfoss"
repo: "Setups-Works/getfoss"
license: "MIT"
stars: 936
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-21"
forks: 53
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2232
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるAndroidアプリの公開状況は、確認したREADMEの記載だけでは確定できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2135013922717491265"]
fetched_at: "2026-12-22T02:01:50.343699+00:00"
---

# GetFoss

## 出来ること

- READMEによると、Android、iOS、Windows、macOS、Linux、Web向けのオープンソースアプリを閲覧でき、プラットフォーム別の検索、アプリのアイコンやREADME由来のスクリーンショットの表示、リリース情報の閲覧に対応する。ダウンロード先は開発者自身のGitHub Releaseで、GetFossはファイルをホストしない。npm、pip、cargo、brew、docker、winget、aptなどのパッケージは、READMEから取得したインストールコマンドを表示する。カタログは毎日更新されるとREADMEに記載されている。

## 目的・背景

- READMEでは、GitHubに公開されたソフトウェアやリリース情報をまとめ、OSやプラットフォーム別に見つけやすくするサービスと説明されている。掲載アプリは各作者に帰属し、それぞれのライセンスに従う。

## 依存関係

- ローカル実行にはNode.js 20以上とnpmが必要。実行時には同梱済みのカタログデータを利用でき、GitHubトークンはingestおよびscanスクリプトを実行する場合にのみ必要とREADMEに記載されている。

## 実行条件

- README記載のQuick startは、リポジトリをcloneし、npm install、apps/web/.env.exampleをapps/web/.env.localへコピーした後、npm run devを実行する手順。モバイルアプリはnpm run mobileで起動するとされ、Expo Goまたはシミュレーターを利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20以上とnpmを用意する。2. `git clone https://github.com/Setups-Works/getfoss.git` を実行し、`cd getfoss` に移動する。3. `npm install` を実行する。4. `cp apps/web/.env.example apps/web/.env.local` を実行する。5. `npm run dev` で開発サーバーを起動する。READMEでは、同梱カタログによりサイトをすぐに動かせるとしている。

## 変更履歴

- 2026-12-22: 初回登録
