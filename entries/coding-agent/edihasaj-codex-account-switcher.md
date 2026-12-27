---
name: "Codex Account Switcher"
genre: "coding-agent"
url: "https://github.com/edihasaj/codex-account-switcher"
repo: "edihasaj/codex-account-switcher"
license: "MIT"
stars: 6
language: "Swift"
created: "2026-08-04"
updated: "2026-10-14"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 22
archived: false
flags: ["unverified"]
risk_notes: "READMEは複数インスタンスの動作を上流が保証していないと明記しています。アプリ更新で調整が必要になる場合があります。独立した実機検証は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ganfanren_ai/status/2132150189301563495"]
fetched_at: "2026-12-27T01:42:17.454255+00:00"
---

# Codex Account Switcher

## 出来ること

- READMEによると、メニューバー、Option-Command-1/2、またはFinder/SpotlightランチャーからPrimary/Secondaryを起動・フォーカスできます。両方をバックグラウンドで動かせます。Secondaryは独立したCodexホームとElectronデータディレクトリを使い、初回起動時に別アカウントへログインします。

## 目的・背景

- Codexデスクトップアプリで2つのアカウント環境を使い分けるためのmacOSメニューバー制御ツールです。READMEでは独立したユーティリティであり、OpenAI公式製品ではないと説明しています。

## 依存関係

- READMEに記載された要件は、Apple Swiftコンパイラを含むXcode Command Line Toolsです。追加の依存関係はREADMEに記載されていません。

## 実行条件

- macOS 14以降。署名済みCodexデスクトップアプリを /Applications/ChatGPT.app または ~/Applications/ChatGPT.app にインストールしていること。Xcode Command Line Toolsも必要です。複数インスタンス動作は上流保証ではなく、アプリ更新で調整が必要になる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone https://github.com/edihasaj/codex-account-switcher.git`、`cd codex-account-switcher`、`./install.sh` の順です。Dockの重複ピン整理も行う場合は `./install.sh --fix-dock`。Secondaryの初回起動時に2つ目のアカウントへログインします。

## 変更履歴

- 2026-12-27: 初回登録
