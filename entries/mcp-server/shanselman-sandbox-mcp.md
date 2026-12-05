---
name: "sandbox-mcp"
genre: "mcp-server"
url: "https://github.com/shanselman/sandbox-mcp"
repo: "shanselman/sandbox-mcp"
license: "MIT"
stars: 495
language: "JavaScript"
created: "2026-11-06"
updated: "2026-11-15"
forks: 25
open_issues: 1
commits_30d: 61
commit_cadence: "daily"
commits_90d: 61
size_kb: 2309
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119464919863382163"]
fetched_at: "2026-11-22T13:45:14.157505+00:00"
---

# sandbox-mcp

> 出典の確認日時: 2026-11-22 13:44 UTC ～ 2026-11-22 13:45 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Windows Sandbox上に毎回新しいWindows環境を作り、Windowsアプリの展開、UI Automationによる操作、依存関係の診断、プロセス状態・終了コード・クラッシュイベント・レポートなどの証拠保存を行う。CLI単独で利用でき、必要に応じてMCPアダプターを設定できる。ネットワークはオフ、ファイアウォール、オンを選択できる。

## 目的・背景

- 開発PCでは動くWindowsアプリが、利用者の新しいPCで必要なランタイム不足などにより失敗する状況を調べるため、クリーンなWindows環境でインストール・起動・操作を確認する。READMEは、VC++ランタイム不足による失敗と、明示的なランタイム導入後の実行例を測定結果として掲載している。全てのWindowsアプリやハードウェア依存の処理がSandboxで動くことを保証するものではない。

## 依存関係

- ホストにWindows Sandboxと、Windows Sandboxの自動化に使うwsb CLIが必要。v1.2.0の配布物にはNode.jsが同梱され、READMEによればNode/npmの別途インストールは不要。アプリの前提ランタイムは暗黙には導入されず、必要な場合は明示的にprovisionを要求する。

## 実行条件

- Windows Sandboxを利用できるWindows環境が前提。READMEの比較表ではWindows Pro/Enterpriseで無料と記載されている。Sandboxは起動ごとに新規状態となり、閉じると破棄される。README記載のGUIサンプルは一連の処理に約40〜50秒。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のエージェント向けセットアップ手順（https://raw.githubusercontent.com/shanselman/sandbox-mcp/main/docs/agent-setup.md）に従い、v1.2.0の検証済みリリースを導入する。まずCLIを利用し、エージェントにMCPインターフェースが必要な場合のみ任意のMCPアダプターを設定する。管理者権限の変更や再起動の前には確認するよう、READMEのセットアップ例が指示している。

## 変更履歴

- 2026-12-05: 初回登録
