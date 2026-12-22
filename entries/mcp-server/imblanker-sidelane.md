---
name: "Sidelane"
genre: "mcp-server"
url: "https://github.com/imBlanker/sidelane"
flags: ["unverified"]
risk_notes: "WindowsのMSAA実装とNode 20+・Chrome/Edge 116+という要件は、添付READMEの取得範囲では確認できない。"
repo: "imBlanker/sidelane"
stars: 1
forks: 0
open_issues: 0
size_kb: 718
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134817134891168178"]
fetched_at: "2026-12-21T07:28:08.894320+00:00"
---

# Sidelane

## 出来ること

- READMEによると、既存ブラウザープロファイル内にエージェント専用の非フォーカスウィンドウを設け、DevTools経由でページにクリックと入力を送る。セッションごとに操作範囲を分離し、ツールバーや Alt+Shift+S で操作権を引き継げる。同一サイトのログイン状態やカートは共有される。

## 目的・背景

- デスクトップ操作によるカーソル・キーボードの競合を避けつつ、既存のログイン状態を利用するためのMCPサーバー。READMEでは認証情報をコピーせず、ブラウザーのプロファイルを共有する方式を説明している。

## 依存関係

- ブラウザー拡張、chrome.debugger、MCPのstdio接続、ローカルサービスを使用する構成。デスクトップ操作用のネイティブヘルパーも記載されている。

## 実行条件

- ブラウザー操作は既存プロファイル内で行う。WindowsからLinuxへの接続はオプトインで、両側のSidelane、Windowsホストプラグイン、ホスト鍵を確認した非対話SSH接続が必要。ネイティブアプリ起動はブラウザーの操作範囲外で、利用者の対応が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows→Linux接続例では、両側のSidelaneとWindowsホストプラグインを更新し、Windows OpenSSHでホスト鍵と非対話ログインを確認する。Windows側に別のstdio MCPサーバーとして {"command":"sidelane","args":["remote","my-linux","/opt/sidelane/dist/cli.js"]} を追加する。パスはLinux側の実際のCLIに合わせる。リモート接続ではMCP全ツールが利用可能になり、デスクトップ操作の承認はWindows側に表示される。

## 変更履歴

- 2026-12-22: 初回登録
