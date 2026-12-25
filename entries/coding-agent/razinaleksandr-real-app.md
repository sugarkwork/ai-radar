---
name: "Real"
genre: "coding-agent"
url: "https://github.com/RazinAleksandr/real-app"
flags: ["unverified"]
risk_notes: "READMEによるとWindows版インストーラーはコード署名未対応。WindowsではSpaceウィンドウ、VS Code連携、グローバルの⌘Kパネルが使えない。CodexのセッションはReal終了時に停止する。Mac版のソースビルドには非公開のctxが必要。"
repo: "RazinAleksandr/real-app"
stars: 43
forks: 2
open_issues: 9
size_kb: 138377
language: "JavaScript"
created: "2026-12-05"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TheArthiAI/status/2133468240940855400"]
fetched_at: "2026-12-25T05:50:06.073500+00:00"
---

# Real

## 出来ること

- Claude CodeとCodexの複数セッションを一覧表示し、作業中・回答待ち・開いている状態をMapで確認できる。Wallでは最大12チャットのライブ端末を並べられる。プロジェクト別のメモ、検索、ホワイトボードも備えるとREADMEは説明する。ProactiveはSpaceごとに有効化し、提案の送信にはYesの操作が必要。

## 目的・背景

- 複数のコーディングエージェントを並行運用する際に、セッションの状況や回答が必要な箇所をまとめて把握するためのアプリ。READMEによると、チャットは端末からも開ける通常のセッションとして保持される。

## 依存関係

- Claude Codeを利用するにはインストールとサインインが必要。Codexを使う場合はCodexも必要。READMEはNodeサーバー、React UI、Swiftシェルを構成要素として挙げる。

## 実行条件

- MacはApple silicon、macOS 13.3以降。Windowsは10 version 1903以降または11のx64。Linuxサーバーではブラウザーから利用できるが、Macのウィンドウ機能とVS Code機能はない。iPhone版はTestFlightベータ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeを利用する場合はインストールしてサインインし、Codexを使う場合はそちらも用意する。Macでは `brew install --cask razinaleksandr/real/real` を実行する。WindowsではREADMEのReal-Setup.exeを入手して起動する。初回起動時に左側の＋を押して作業フォルダーを選ぶとSpaceが作成される。

## 変更履歴

- 2026-12-25: 初回登録
