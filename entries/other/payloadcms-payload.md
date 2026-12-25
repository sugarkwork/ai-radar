---
name: "Payload"
genre: "other"
url: "https://github.com/payloadcms/payload"
flags: ["unverified"]
risk_notes: "必要ソフトウェアの具体的なバージョンは添付READMEに記載がなく、インストール文書への参照のみ。"
repo: "payloadcms/payload"
stars: 46386
forks: 4647
open_issues: 2014
size_kb: 257185
language: "TypeScript"
created: "2021-01-05"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136175080149602639"]
fetched_at: "2026-12-25T05:19:32.743522+00:00"
---

# Payload

## 出来ること

- React管理画面のカスタマイズ、認証、下書き・バージョン管理、ローカライズ、ブロック構成のレイアウト編集、アクセス制御、文書・フィールド単位のフックを提供する。TypeScriptのデータ型自動生成とReact Server ComponentsからのDB直接クエリもREADMEに記載されている。

## 目的・背景

- Webサイトやアプリのコンテンツ管理をNext.jsのアプリ内に組み込むためのオープンソースCMS兼アプリケーションフレームワーク。管理画面とバックエンドを拡張できる。

## 依存関係

- Next.js、React、TypeScriptを利用する構成。公式READMEは必要ソフトウェアの詳細をインストール文書に案内している。

## 実行条件

- 既存のNext.jsの/appフォルダーに組み込める。CloudflareのWorkers・R2・D1、またはVercelのNext.js・Neon・Vercel Blobを使用するデプロイ構成がREADMEに示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式インストール文書で必要ソフトウェアを確認し、`pnpx create-payload-app@latest` を実行する。Webサイトの雛形を使う場合は `pnpx create-payload-app@latest -t website` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
