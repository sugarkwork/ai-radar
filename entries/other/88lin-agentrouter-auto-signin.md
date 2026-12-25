---
name: "agentrouter-auto-signin"
genre: "other"
url: "https://github.com/88lin/agentrouter-auto-signin"
flags: ["unverified"]
risk_notes: "READMEが説明する補実行は、電源断などで逃した定期タスクの再実行。過去の日付の签到を遡って取得できるとは確認できない。無料额度の金額・継続条件はREADMEのスポンサー記載のみで、公式料金条件としては未確認。"
repo: "88lin/agentrouter-auto-signin"
stars: 80
forks: 6
open_issues: 3
size_kb: 630
language: "Python"
created: "2026-09-10"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2133446091357983008"]
fetched_at: "2026-12-25T06:35:36.161327+00:00"
---

# agentrouter-auto-signin

## 出来ること

- 作者のREADMEによると、AgentRouterとAny Routerの签到処理と残高照会を共通の入口から実行できる。複数アカウントの設定、サイト別プロセス、JSON形式の結果集計、ログ出力を備える。手動のautoと、当日処理済みのサイトをスキップするsilentを使い分ける。AgentRouterではログイン成功が签到に相当し、Any Routerでは専用のPOSTエンドポイントを使う。

## 目的・背景

- 複数のAI APIプラットフォームで日次签到を手動実行する手間を減らすためのツール。READMEではサイト別アダプターを共通の設定と定期タスクで管理する構成を説明している。残高はサイトから取得し、AgentRouterではquota_per_unitを使って換算すると作者は説明している。

## 依存関係

- READMEの導入手順ではrequestsをインストールする。Windowsではrequirements.txtからのインストールも案内されている。定期実行にはWindowsのタスクスケジューラ、macOSのlaunchd、Linuxのcronを使用する。

## 実行条件

- READMEの対応表記はPython 3.8以上、Windows・macOS・Linux。AgentRouterはメールアドレスを紐付け、メールとパスワードで一度ログインできる状態が必要。Any Routerは個人アクセストークンを推奨し、READMEではメールとパスワードの設定にも対応すると説明している。認証情報はローカルのconfig.jsonに設定する。Windowsの定期実行では30分ごとにsilentを起動し、StartWhenAvailableで停止中に逃したタスクを次回ログイン後に実行すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m pip install requests` で依存関係を導入する。
2. `config.example.json` を `config.json` にコピーし、sites配列に対象サイトとアカウントを設定する。
3. `python checkin.py diagnose` でサイトの到達性を確認する。この処理はアカウントに触れないとREADMEに記載されている。
4. `python checkin.py auto` を実行し、resultがOKでreportに残高が表示されるか確認する。
5. 定期実行する場合、Windowsでは `powershell -ExecutionPolicy Bypass -File .\install-windows.ps1` を使用する。macOSはcheckin.plist.example、LinuxはREADMEのcron設定例を参照する。
6. `logs/checkin.log` で集計結果を確認する。終了コードはOKが0、PARTIALが1、FAILとCONFIG_ERRORが2と記載されている。

## 変更履歴

- 2026-12-25: 初回登録
