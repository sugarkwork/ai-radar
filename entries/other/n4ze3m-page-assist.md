---
name: "Page Assist"
genre: "other"
url: "https://github.com/n4ze3m/page-assist"
flags: ["unverified"]
risk_notes: "投稿にある画像altテキストの読み上げ修正とシステムプロンプト変数は、添付READMEでは確認できない。"
repo: "n4ze3m/page-assist"
stars: 8386
forks: 840
open_issues: 383
size_kb: 9972
language: "TypeScript"
created: "2023-04-09"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 25
commits_90d: 77
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/page_assist/status/2122004979439542755"]
fetched_at: "2026-12-21T12:01:50.893788+00:00"
---

# Page Assist

## 出来ること

- READMEによると、Webページ上のサイドバーや別タブのWeb UIからAIモデルと対話できる。閲覧中のページ内容について質問する機能もある。Ollama、Chrome AI（Gemini Nano）、OpenAI API互換エンドポイントをローカルAIプロバイダーとして掲載している。

## 目的・背景

- 閲覧中の情報について、ブラウザー内からAIモデルに質問できるようにする拡張機能。

## 依存関係

- 手動ビルドの前提としてBun、Ollama、OpenAI API互換エンドポイントが列挙されている。READMEはLM Studioやllamafileを互換エンドポイントの例に挙げている。Bunで問題が起きた場合はnpmを使うよう案内している。

## 実行条件

- READMEではChrome、Brave、Firefox、Edge、Vivaldi、LibreWolf、Zen Browserの全3機能を対応と表示。OperaとArcではWeb UIのみ対応と表示。手動導入時は拡張機能の開発者向け読み込み手順を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Chrome Web Store、Firefox Add-ons、Edge Add-onsのいずれかのリンクから導入する。
2. 拡張アイコンを押してWeb UIを開く。サイドバーはコンテキストメニューまたは既定のCtrl+Shift+Yで開く。
3. 手動ビルドする場合は `git clone https://github.com/n4ze3m/page-assist.git`、`cd page-assist`、`bun install`、`bun run build` を順に実行する。Chromeでは `chrome://extensions` でデベロッパーモードを有効にし、`build` をパッケージ化されていない拡張機能として読み込む。Firefoxでは `about:addons` から `build/manifest.json` を一時的なアドオンとして読み込む。

## 変更履歴

- 2026-12-22: 初回登録
