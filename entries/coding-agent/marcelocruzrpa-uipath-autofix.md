---
name: "UiPath Autofix"
genre: "coding-agent"
url: "https://github.com/marcelocruzrpa/uipath-autofix"
repo: "marcelocruzrpa/uipath-autofix"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-11-22"
updated: "2027-01-01"
forks: 0
open_issues: 1
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 45
size_kb: 669
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、エラー本文とログがClaudeおよびGitHubへ送られ、個人情報は自動で隠されないと説明されている。ログに個人情報や認証情報を含めない運用が必要。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2126307733473206348"]
fetched_at: "2027-01-02T03:33:01.062891+00:00"
---

# UiPath Autofix

## 出来ること

- UiPath Orchestratorの失敗ジョブについて、診断し、対応するUiPathプロジェクトの修正を試みる。修正がプロジェクトチェックを通れば、根本原因・変更内容・チェック結果・費用を記したプルリクエストを作成する。修正できない場合などは診断付きIssueを作成し、既存の未解決タスクやマージ済み修正に該当する場合はコメントを残す。

## 目的・背景

- READMEによると、FaultTriageフローが障害の分類と後続処理を担い、このActionはコード修正が必要な障害に対応する。システム停止やサインインなどコード外の原因は担当者へのタスクになる。

## 依存関係

- 導入にはプロジェクトリポジトリのGitHub Actions、ANTHROPIC_API_KEYが必要。ジョブ情報を読み取る場合は、読み取り専用のUiPath External Applicationに由来するUIPATH_CLIENT_ID、UIPATH_CLIENT_SECRET、UIPATH_TENANTも設定する。README記載のPython coded agent/functionチェックではruffを使う。

## 実行条件

- プロジェクトリポジトリにcaller workflowを置き、GitHub Actionsでプルリクエストの作成・承認を許可する設定が必要。対象チェックはプロジェクト種別によって異なり、RPAのAnalyze and packはWindows上で実行する。READMEでは、プロセス自体はCIで実行せず、検証はプロンプトやルールの正しさを判定しないと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `templates/project-caller.yml`をプロジェクトリポジトリの`.github/workflows/uipath-autofix.yml`へコピーする（修正対象ブランチが別なら、そのブランチにも配置）。
2. `ANTHROPIC_API_KEY`をSecretに登録する。ジョブ読み取りを使う場合は、読み取り専用UiPath External Applicationの認証情報と`UIPATH_TENANT`も設定する。
3. リポジトリのActions設定で、GitHub Actionsによるプルリクエスト作成・承認を有効にする。
4. FaultTriageフローの`FaultTriageConfig`テーブルに対象プロセスを追加する。

## 変更履歴

- 2027-01-02: 初回登録
