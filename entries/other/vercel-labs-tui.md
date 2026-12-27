---
name: "tui"
genre: "other"
url: "https://github.com/vercel-labs/tui"
repo: "vercel-labs/tui"
stars: 992
language: "TypeScript"
created: "2026-12-05"
updated: "2026-12-25"
forks: 46
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8191
archived: false
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "実験的なライブラリで、READMEは1.0より前にAPIが変更される可能性を記載している。パフォーマンス値はREADME記載のベンチマーク主張であり、ここでは独立実測していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131917885106733450"]
fetched_at: "2026-12-27T06:27:51.321743+00:00"
---

# tui

## 出来ること

- TypeScriptでターミナルアプリを作成するライブラリ。`runApp`で画面を描画し、キー入力、貼り付け、マウス操作、Unicode幅、画面差分を扱う。Node.js 24以降で実行でき、scriptcで単一のネイティブ実行ファイルにビルドできる。コンポーネント、プロンプト、Markdown描画、チャート、画像、アニメーション用関数などを含む。`tui/agent`は実行中のアプリを` snapshot`と`act`で操作するMCPサーバーとしてREADMEに記載されている。

## 目的・背景

- READMEは、TypeScript製ターミナルアプリを作るためのライブラリと説明している。実験的なプロジェクトで、1.0より前にAPIが変更される可能性がある。

## 依存関係

- README記載の導入方法はnpmで`tui`をインストールするもの。ネイティブビルドにはclangとリンカーが必要。インストール時にscriptcも導入される。

## 実行条件

- Node.js 24以降。ネイティブビルドにはclangとリンカーが必要。READMEはQuick Startに追加の前提条件があるとしているが、その内容は添付資料に含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install tui`を実行する。
2. `npx tui init my-app`で雛形を作り、`cd my-app`と`npm install`を実行する。
3. `app.ts`を編集し、`node app.ts`で実行する。
4. ネイティブ実行ファイルを作る場合は`npx tui build`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
