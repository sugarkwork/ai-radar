---
name: "Another"
genre: "mcp-server"
url: "https://github.com/Zfinix/another"
repo: "Zfinix/another"
license: "MIT"
stars: 949
language: "TypeScript"
created: "2026-03-29"
updated: "2027-01-01"
forks: 85
open_issues: 4
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 89
size_kb: 20263
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2130188375537725500"]
fetched_at: "2027-01-02T03:13:54.067683+00:00"
---

# Another

## 出来ること

- Android端末をミラーリングして操作できる。USB、Wi-Fi、Android Studioエミュレーター、Tailscale経由の端末に対応し、複数端末を個別ウィンドウで表示できる。APKやファイルの転送、端末通知のmacOS通知表示、マクロの記録・再生にも対応。内蔵MCPサーバーは24個のツールを提供し、CLIからも操作できる。

## 目的・背景

- READMEでは、MacからAndroid端末をミラーリング・操作し、AIエージェントはMCPサーバー、スクリプトは`another`コマンドを通じて端末を操作するツールとして説明されている。

## 依存関係

- READMEはTauriとRustで構築されていると説明している。端末側では独自のキャプチャサーバーを起動し、scrcpy-server 2.7をフォールバックとして利用できる。詳細なビルド依存関係はREADME本文からは確認できない。

## 実行条件

- READMEにはmacOS（Apple Silicon・Intel）、Linux、Windows向けの配布形式が記載されている。インストールスクリプトはmacOSとLinux向け。MCPサーバーはアプリとともに起動し、localhostのみで利用する説明がある。Android 11以降では端末音声をMacで再生できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDownloadリンクから利用環境向けのリリースを取得する。macOSまたはLinuxでは、README記載のインストールスクリプトを使ってアプリと`another`コマンドをインストールできる。MCPを使う場合はアプリの「AI and CLI」ページでサーバーを有効にし、利用するクライアントの設定を行う。

## 変更履歴

- 2027-01-02: 初回登録
