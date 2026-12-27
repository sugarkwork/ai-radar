---
name: "chort"
genre: "coding-agent"
url: "https://github.com/deeflect/chort"
repo: "deeflect/chort"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "READMEでは配布版はmacOS Apple silicon向けベータとされている。ソースからの実行にはNode.js 22.23.4以降、npm、Google Chromeが必要。READMEに記載のない対応OSや自然言語対応は不明。"
stars: 30
forks: 2
open_issues: 2
size_kb: 34449
language: "TypeScript"
created: "2026-11-20"
updated: "2026-12-25"
archived: false
commits_30d: 34
commits_90d: 39
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131256412999491905"]
fetched_at: "2026-12-27T21:07:10.851207+00:00"
---

# chort

## 出来ること

- 公式READMEによると、React/Vite/Next.jsのローカルリポジトリをキャンバスにリンクして、構成図、ボード、ソースへのテキスト・スタイル・トークン編集を扱える。デザインシステムの静的検査、ブラウザーUIの機械的lint、キャンバスからコードへの移植と差分検出、ローカルMCP経由でのエージェント接続も説明されている。

## 目的・背景

- コーディングエージェントを使ったUI設計・実装のための、ローカル中心のmacOS作業環境としてREADMEに記載されている。機能と効果はREADMEの説明に基づくもので、独立した動作検証はしていない。

## 依存関係

- ソース実行にはNode.js 22.23.4以降、npm、Google Chromeが必要。配布アプリはヘッドレスChromiumとランタイムを同梱し、Chrome・Node・npmのインストールは不要とREADMEに記載されている。

## 実行条件

- READMEは配布ベータをmacOS Apple silicon向けと記載。ソースからはリポジトリのルートで npm ci の後に npm run dev -- /absolute/path/to/workspace を実行する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース実行の場合、Node.js 22.23.4以降、npm、Google Chromeを用意し、README記載のとおりリポジトリのルートで npm ci、続けて npm run dev -- /absolute/path/to/workspace を実行する。デスクトップアプリでは Settings → Agents から対応エージェントを接続する手順がREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
