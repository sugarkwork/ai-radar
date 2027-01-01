---
name: "Epic Design System"
genre: "other"
url: "https://github.com/EpicGames/Epic-Design-System"
flags: ["unverified"]
risk_notes: "このリポジトリはv3.13.0時点のスナップショットで、更新予定は保証されず、API・トークン・アイコンは変更される場合があります。GitHubでのサポートはありません。投稿にあるコンポーネント数やアイコン数、暗色テーマの具体的な内容は添付READMEでは確認できません。"
repo: "EpicGames/Epic-Design-System"
stars: 72
forks: 11
open_issues: 0
size_kb: 2031
language: "TypeScript"
created: "2026-09-14"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/awe0_io/status/2138893159841026357"]
fetched_at: "2027-01-01T18:53:28.408034+00:00"
---

# Epic Design System

## 出来ること

- Epic Design System v3.13.0由来のWebパッケージを提供します。READMEにはReactコンポーネントライブラリ、JS・CSS・Sass・JSON形式のデザイントークン、SVGアイコン、InterとRecursive Monoのフォントパッケージが記載されています。

## 目的・背景

- Epic Gamesが開発するデザインシステムのWebパッケージ群のソースを公開したリポジトリです。デザインシステム本体はリポジトリ外で開発され、更新時期は保証されていません。

## 依存関係

- @epicgames/eds-reactはReact、react-dom、react-isの18または19をpeer dependencyとして要求します。

## 実行条件

- ソースからビルドする場合はNode 24以上とpnpm 12が必要です。公開済みのnpmパッケージを利用する手順もREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactコンポーネントを使う場合は `npm install @epicgames/eds-react` を実行します。READMEに従い、ルート要素にdensity theme classを適用すると、コンポーネントのスタイルがCSSカスタムプロパティを使って解決されます。フォントを使う場合は `@epicgames/epic-typeface-inter` と `@epicgames/epic-typeface-recursive` を追加し、アプリのエントリーファイルで各パッケージを一度importします。

## 変更履歴

- 2027-01-01: 初回登録
