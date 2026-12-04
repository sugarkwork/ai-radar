---
name: "webEmbedding"
genre: "mcp-server"
url: "https://github.com/jongko54/webEmbedding"
repo: "jongko54/webEmbedding"
license: "MIT"
stars: 15
language: "Python"
created: "2026-04-15"
updated: "2026-11-25"
forks: 2
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 14
size_kb: 3234
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120082787034452346"]
fetched_at: "2026-11-28T03:18:15.881641+00:00"
---

# webEmbedding

## 出来ること

- READMEによると、URLを調査して、可能なら元ページを埋め込み再利用し、難しい場合は取得したDOM・HTML・スタイル・画像などを使ってオフラインHTMLスナップショットまたは範囲を限定した再構築を行います。スクリーンショット、DOM、計算済みスタイル、操作状態、レスポンシブ表示を検証する機能も記載されています。

## 目的・背景

- READMEでは、スクリーンショットだけを頼りに再現するのではなく、ページの実行時情報やネットワークの証拠を取得し、再利用可能なものは再利用し、必要な場合だけ再構築する方針を説明しています。作者はローカルベンチマークのスコア例を掲載していますが、これは作者の報告です。

## 依存関係

- README記載の要件はNode.js 18以上、Python 3.9以上、ローカルで利用可能なChromeまたはChromiumです。パッケージはplaywright-coreを使い、ブラウザー自体は自動ダウンロードしないと記載されています。

## 実行条件

- ローカルCLIまたはstdio MCPサーバーとして利用します。READMEにはnpmでの導入、`web-embedding install`、`web-embedding doctor`、CLIでのクローン例、MCPクライアント設定例があります。ホスト型のApps SDK受付エンドポイントはURLの振り分け等に限定され、完全なブラウザー取得や再構築はローカル利用と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`npm install -g web-embedding`の後に`web-embedding install`、`web-embedding doctor`を実行し、`web-embedding clone --url https://developer.mozilla.org/en-US/ --output-dir ./.tmp/mdn-clone --wait-seconds 2 --timeout-seconds 35 --breakpoints mobile tablet`でページを取得します。Codex CLIでは`codex mcp add web-embedding -- npx -y web-embedding@latest mcp`という登録例もあります。

## 変更履歴

- 2026-12-04: 初回登録
