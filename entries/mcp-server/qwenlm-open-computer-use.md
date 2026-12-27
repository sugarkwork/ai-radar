---
name: "Open Computer Use"
genre: "mcp-server"
url: "https://github.com/QwenLM/open-computer-use"
repo: "QwenLM/open-computer-use"
license: "Apache-2.0"
stars: 392
language: "Rust"
created: "2026-06-01"
updated: "2026-12-27"
forks: 49
open_issues: 5
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 19
size_kb: 9191
archived: false
flags: ["unverified"]
risk_notes: "0.28開発スナップショットで、安定版リリースではない。READMEにはmacOSネイティブクラッシュの調査が未解決とあり、修正済みとは確認できない。公開npmパッケージとネイティブ0.28リリース資産は未公開で、リリース用インストール手順はまだ利用できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131329903941300448"]
fetched_at: "2026-12-27T19:06:20.972406+00:00"
---

# Open Computer Use

## 出来ること

- AIエージェント向けのComputer Use／Browser Useランタイム。ネイティブデスクトップドライバー、TypeScript・Python SDK、永続JavaScript MCPサーバー、Chrome拡張を含む。コンポーネントはQwen Codeから独立して実行できるとREADMEに記載。

## 目的・背景

- Qwen Codeから抽出した0.28開発スナップショットで、安定版の新規リリースではない。既存利用者向けにパッケージ名、実行ファイル名、拡張機能の識別情報を維持している。

## 依存関係

- Node.js 22以降、Corepack、Rustup、Python 3、ネイティブC/C++コンパイラーが必要。macOSはXcode Command Line Tools、Linuxはbuild-essential、pkg-config、libx11-dev、libxi-dev、libxtst-dev、libxext-dev、WindowsはVisual Studio C++ build toolsとWindows SDKをREADMEが指定。

## 実行条件

- デスクトップ自動化はmacOS、Windows、Linux X11/XWaylandに対応し、ネイティブWaylandは非対応。Browser Useのネイティブホスト登録はmacOS、Linux、Windowsに対応し、Chrome、Chromium／Chrome for Testing、Edgeを対象とする。デスクトップアクセスにはOS標準の権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/QwenLM/open-computer-use.git`、`cd open-computer-use`、`corepack pnpm install --frozen-lockfile`、`npm run build`、`npm run build:native`、`npm run stage:uniffi --workspace=@qwen-code/cua-sdk`。MCPクライアントにはNode実行ファイルの絶対パスと`packages/node-repl/dist/index.js`の絶対パスをstdioサーバーとして設定する。サーバーは`js`と`js_reset`を提供する。Browser UseにはChrome拡張とネイティブホストの追加設定が必要。

## 変更履歴

- 2026-12-27: 初回登録
