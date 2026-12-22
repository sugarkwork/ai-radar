---
name: "Pi Config"
genre: "coding-agent"
url: "https://github.com/HazAT/pi-config"
repo: "HazAT/pi-config"
license: "MIT"
stars: 464
language: "Python"
created: "2026-01-31"
updated: "2026-08-25"
forks: 42
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 783
archived: false
flags: ["unverified"]
risk_notes: "README記載のセットアップ手順はこの場では実行確認していない。macOSではsetup.shがuvを使ってmacOS Harness runtimeを導入すると記載されている。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135269253594964264"]
fetched_at: "2026-12-22T17:30:06.302303+00:00"
---

# Pi Config

## 出来ること

- Pi Coding Agent向けの個人用グローバル設定をまとめ、skills、prompt templates、extensions、model configurationを共有できます。READMEでは、`/plan`、`/todos`、`/execute`、`/review`の4つのprompt commandによるセッションファイル中心の作業手順も説明しています。

## 目的・背景

- Piの共通設定と作業用資材を`~/.pi/agent/`に置いて利用する構成です。READMEによると、計画・todo作成・実行・レビューの引き継ぎ情報はPiの現在のセッションファイルの隣にMarkdownで保存されます。

## 依存関係

- READMEは、Git-backed packagesの導入をsetup.shが行うと説明しています。macOSではmacOS Harness runtimeをuvで導入します。利用するproviderの認証情報は`~/.pi/agent/auth.json`に追加する必要があります。

## 実行条件

- README記載の手順では、リポジトリを`~/.pi/agent/`に配置して`./setup.sh`を実行します。setup.shはこの配置先を前提とし、既存の`settings.json`を保持します。`/plan`、`/todos`、`/execute`には`PI_SESSION_FILE`が必要です。OS別の全要件はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順:
```bash
mkdir -p ~/.pi
git clone git@github.com:HazAT/pi-config ~/.pi/agent
cd ~/.pi/agent && ./setup.sh
```
その後、`~/.pi/agent/auth.json`にprovider credentialsを追加してPiを再起動します。

## 変更履歴

- 2026-12-22: 初回登録
