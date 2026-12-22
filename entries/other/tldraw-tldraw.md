---
name: "tldraw"
genre: "other"
url: "https://github.com/tldraw/tldraw"
repo: "tldraw/tldraw"
license: "unknown"
flags: ["unverified"]
risk_notes: "SDKの本番利用にはライセンスキーが必要。スターターキットはMITと記載されており、SDKとは利用条件が異なる。投稿の「モーションデザインスタジオ」という評価を直接裏付ける動画生成機能はREADMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 51923
forks: 3640
open_issues: 462
size_kb: 1724017
language: "TypeScript"
created: "2021-05-09"
updated: "2026-12-18"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134924079996317904"]
fetched_at: "2026-12-21T13:24:42.877879+00:00"
---

# tldraw

## 出来ること

- 図形、矢印、リッチテキスト、画像・動画を扱うキャンバスを構築できる。Editor APIで実行時に操作でき、独自の図形・ツール・UIを拡張できる。公式READMEは、キャンバスを読み取り変更するAgentスターターキットを紹介している。

## 目的・背景

- Reactアプリにホワイトボードや視覚的な編集環境を組み込むためのSDK。LLM連携用の構成要素やワークフロー、画像生成パイプラインのスターターキットも紹介されている。

## 依存関係

- 利用例ではReactアプリに npm パッケージ tldraw を導入する。共同編集のスターターキットは @tldraw/sync と Cloudflare Durable Objects を使用する。

## 実行条件

- SDKはブラウザーで動作するとREADMEに記載。リポジトリのローカル開発には Node.js ^20.0.0、Corepack、pnpm を使用する。SDKの本番利用にはライセンスキーが必要。OS別の要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactアプリで `npm i tldraw` を実行する。`import { Tldraw } from 'tldraw'` と `import 'tldraw/tldraw.css'` を追加し、`<div style={{ position: 'fixed', inset: 0 }}><Tldraw /></div>` を描画する。スターターキットを使う場合は `npx create-tldraw@latest` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
