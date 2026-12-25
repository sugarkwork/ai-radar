---
name: "Linker"
genre: "mcp-server"
url: "https://github.com/chenhg5/linker"
repo: "chenhg5/linker"
license: "GPL-3.0"
stars: 852
language: "Go"
created: "2026-11-30"
updated: "2026-12-25"
forks: 85
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 43753
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/fhwofjow51260/status/2133186572443156633"]
fetched_at: "2026-12-25T20:44:24.376065+00:00"
---

# Linker

## 出来ること

- sing-boxを利用するプロキシクライアント。共有リンクやサブスクリプション、Clash/mihomo設定などを取り込み、アプリやサイトごとに接続先を指定できます。通信状況や、リクエストに適用されるルールとノードを確認できます。CLI、ローカルHTTP API、MCPサーバー、インストール可能なスキルを提供します。

## 目的・背景

- デスクトップ操作とエージェントからの自動化を同じプロキシエンジンで扱い、経路選択や通信状況の確認を可能にするツールとして説明されています。

## 依存関係

- プロキシエンジンにsing-boxを使用。LinuxデスクトップアプリにはGTK 4とWebKitGTK 6.0が必要です。Windowsデスクトップ版にはWebView2が必要です。

## 実行条件

- デスクトップ版とCLIはmacOS、Windows、Linuxに対応。READMEにはOpenWrt向けパッケージとAndroid版も記載されています。LinuxデスクトップアプリはGTK 4とWebKitGTK 6.0を必要とし、Windows版はWebView2を必要とします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startと各プラットフォーム向け案内に従い、対象環境のリリースパッケージを入手して起動します。CLIはアーカイブ内の実行ファイルを展開しPATHに配置。エージェント連携はREADMEからConnect your agentの手順を参照してください。

## 変更履歴

- 2026-12-25: 初回登録
