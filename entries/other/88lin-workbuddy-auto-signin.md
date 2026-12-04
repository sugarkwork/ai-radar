---
name: "workbuddy-auto-signin — WorkBuddy・Qoder 自動サインインスクリプト"
genre: "other"
url: "https://github.com/88lin/workbuddy-auto-signin"
repo: "88lin/workbuddy-auto-signin"
license: "MIT"
stars: 2856
language: "Python"
created: "2026-08-18"
updated: "2026-12-02"
forks: 240
open_issues: 3
commits_30d: 25
commit_cadence: "daily"
commits_90d: 75
size_kb: 1078
archived: false
flags: ["unverified"]
risk_notes: "Qoder の利用には対象バージョンのデスクトップアプリへのログインとキャンペーン資格が必要。WorkBuddy の API はデスクトップ版からのリバースエンジニアリングとREADMEに記載されており、仕様変更で動作しなくなる可能性がある。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/fhwofjow51260/status/2120508940698148955"]
fetched_at: "2026-12-03T08:18:12.705838+00:00"
---

# workbuddy-auto-signin — WorkBuddy・Qoder 自動サインインスクリプト

## 出来ること

- READMEによると、WorkBuddy のサインイン報酬と、活動資格のある Qoder アカウントのデイリー Credits を取得する、別々の Python スクリプトを提供する。WorkBuddy では成長センターのタスクや報酬処理も説明されている。定期実行は WorkBuddy の自動化機能を使う方法と、Windows のタスクスケジューラまたは macOS の launchd を使う方法がある。

## 目的・背景

- 作者は、WorkBuddy のサインイン用 API がデスクトップ版からのリバースエンジニアリングに基づき、サービス側の変更で動作しなくなる可能性があると説明している。成長センターの報酬を定期的に回収し、サインインを補う用途も挙げている。これらはREADMEに記載された作者の説明であり、独立した動作検証ではない。

## 依存関係

- READMEでは、Python 標準ライブラリと WorkBuddy に付属するランタイムを使い、追加の pip パッケージや Node.js は不要としている。認証には利用者の端末にあるログイン情報を使うと説明されている。

## 実行条件

- Python 3 が必要。WorkBuddy 用にはデスクトップアプリへログイン済みであることが前提で、READMEは Linux では CodeBuddy CLI のログイン情報を使う方法も記載している。Qoder のデイリー Credits には対象版のデスクトップアプリへのログインとキャンペーン資格が必要。Windows のシステム定期実行および Qoder CN の定期実行には Windows 8 以上が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して対象スクリプトを実行するか、READMEの手順に沿って定期実行を設定する。Windows はリポジトリ内で `powershell -ExecutionPolicy Bypass -File .\install-windows.ps1` を実行する方法、macOS は `workbuddy-auto-signin.plist.example` のパスを編集して launchd に登録する方法が記載されている。READMEでは、実行前に対象アプリへログインしておくよう案内している。

## 変更履歴

- 2026-12-04: 初回登録
