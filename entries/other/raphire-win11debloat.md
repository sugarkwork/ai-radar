---
name: "Win11Debloat"
genre: "other"
url: "https://github.com/Raphire/Win11Debloat"
repo: "Raphire/Win11Debloat"
license: "MIT"
stars: 63641
language: "PowerShell"
created: "2020-10-27"
updated: "2026-11-15"
forks: 2842
open_issues: 34
commits_30d: 38
commit_cadence: "daily"
commits_90d: 100
size_kb: 3992
archived: false
flags: ["unverified"]
risk_notes: "READMEは使用を自己責任としており、変更によってOS機能へ影響が出ないよう注意したと記載している。実環境での安全性・効果は未確認。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119762930757726540"]
fetched_at: "2026-11-24T20:12:10.826510+00:00"
---

# Win11Debloat

> 出典の確認日時: 2026-11-24 20:11 UTC ～ 2026-11-24 20:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、プリインストールアプリの削除、テレメトリや診断データ・ターゲット広告の無効化、CopilotやRecallなどのAI機能の無効化、スタートメニュー・タスクバー・エクスプローラー等の設定変更に対応する。変更は元に戻せるとREADMEは説明している。

## 目的・背景

- Windowsの整理とカスタマイズを、個別に設定を変更する手間を減らして行うための軽量なPowerShellスクリプト。インストール不要とREADMEに記載されている。

## 依存関係

- READMEで明記された外部依存関係は確認できない。

## 実行条件

- READMEにはWindows向けと記載。従来手順ではZIPを展開し、Run.batを実行してUACを承認する。上級者向け手順は管理者としてPowerShellを開き、実行ポリシーをプロセス内で一時的にBypassにしてWin11Debloat.ps1を実行する。クイック手順ではPowerShellからスクリプトを取得して起動する方法も示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイック手順は、PowerShellまたはTerminalを開き、`& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))`を実行して、画面の指示に従う。コマンドライン引数で動作を調整できるとREADMEに記載されている。

## 変更履歴

- 2026-12-05: 初回登録
