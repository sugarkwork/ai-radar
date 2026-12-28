---
name: "Muse 连接助手"
genre: "mcp-server"
url: "https://github.com/xy-studio/muse-connector"
repo: "xy-studio/muse-connector"
license: "MIT"
stars: 4
language: "Python"
created: "2026-11-09"
updated: "2026-11-09"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "実機での動作は独立確認していない。READMEでは、実行スクリプトは起動ユーザーの権限を持ち、システムレベルのサンドボックスではないと説明されている。Cloudflare転送時はIP制限を本機相当として扱うため、公開利用ではToken管理に注意が必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:35:19.369351+00:00"
---

# Muse 连接助手

## 出来ること

- MuseからHTTP経由でWindows本機へ接続し、設定したディレクトリ内のファイルを一覧・読み取り・書き込みできます。許可形式のコマンドやスクリプト（git、Python、PowerShell）の実行にも対応するとREADMEに記載されています。APIは `/api/health`、`/api/ls`、`/api/cat`、`/api/put`、`/api/exec`。Muse側にはHTTPツール呼び出し機能が必要です。

## 目的・背景

- Museに本機のファイル操作やコマンド実行を提供するローカルHTTPゲートウェイです。READMEは、遠隔デスクトップのような人による画面操作ではなく、AI向けのローカル接続経路と説明しています。

## 依存関係

- README記載の要件はWindows 10以降とPython 3.8以降です。一括起動スクリプトには `pythonw.exe` が必要で、Cloudflareトンネルを使う場合は `cloudflared.exe` も必要です。

## 実行条件

- Windows本機で起動し、`src/config.example.json` を `src/config.local.json` にコピーして `base_dir` を設定します。まずローカルの `/api/health` とToken付き `/api/ls` を確認し、遠隔利用では必要に応じてCloudflareトンネルを設定します。APIは `/api/health` を除き `X-Token` ヘッダーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得して任意のプログラム用ディレクトリに展開する。
2. `src/config.example.json` を `src/config.local.json` にコピーし、存在する業務ディレクトリを `base_dir` に指定する。
3. `src/win_agent_start.bat` を起動し、`/api/health` とToken付き `/api/ls` を確認する。
4. 遠隔接続が必要なら `cloudflared.exe` を準備し、`src/一键启动助手.bat` を実行する。
5. Tokenは `src/token.txt` に生成される。信頼できるMuseの非公開ツール設定にのみ登録し、利用後はサービスとトンネルを個別に停止する。

## 変更履歴

- 2026-12-28: 初回登録
