---
name: "Uppy"
genre: "other"
url: "https://github.com/transloadit/uppy"
repo: "transloadit/uppy"
license: "MIT"
stars: 31131
language: "TypeScript"
created: "2015-11-16"
updated: "2026-12-24"
forks: 2146
open_issues: 139
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 464892
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136684964125241642"]
fetched_at: "2026-12-26T10:10:46.108519+00:00"
---

# Uppy

## 出来ること

- ブラウザーからファイルを選択・プレビューし、S3、Cloudflare R2、Supabase Storage、Vercel Blob、自前サーバーなどへアップロードするJavaScriptライブラリ。tus標準による再開可能アップロードに対応するとREADMEに記載されています。React、Next.js、Vue、Svelte、Angularとの連携も案内されています。

## 目的・背景

- ファイルアップロード機能をアプリに組み込み、ファイル選択、プレビュー、アップロードや任意の処理を扱うためのモジュール式ライブラリとしてREADMEで紹介されています。

## 依存関係

- READMEの例では `@uppy/core`、`@uppy/dashboard`、`@uppy/tus` をnpmでインストールします。Google Drive、Dropbox、Box、リモートURLなどのソース連携にはサーバー側コンポーネント `@uppy/companion` が必要と記載されています。

## 実行条件

- JavaScriptを使うアプリケーションで利用します。READMEにはplain JS/HTMLおよびReact、Svelte、Vue、Angularとの連携が記載されています。具体的な対応ブラウザーの条件は、提供されたREADME抜粋からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのインストール例に従い `npm install @uppy/core @uppy/dashboard @uppy/tus` を実行し、Uppy、Dashboard、Tusを読み込みます。Dashboardを画面要素に接続し、Tusの `endpoint` にアップロード先を指定します。例では `https://tusd.tusdemo.net/files/` が使われています。

## 変更履歴

- 2026-12-26: 初回登録
