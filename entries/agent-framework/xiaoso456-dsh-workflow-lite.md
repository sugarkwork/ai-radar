---
name: "DeepSeek Harness 用の可視化ワークフロープラグイン"
genre: "agent-framework"
url: "https://github.com/xiaoso456/dsh-workflow-lite"
repo: "xiaoso456/dsh-workflow-lite"
license: "unknown"
stars: 304
language: "TypeScript"
created: "2026-10-08"
updated: "2026-11-22"
forks: 486
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 46930
archived: false
flags: ["unverified"]
risk_notes: "実験段階で、機能やデータ形式は後続版で非互換になる可能性がある。トリガーは特に設定のやり直しや再構築が必要になる可能性があるとREADMEに記載。GitHub APIのlicenseはunknownだが、READMEはMITと記載しており、ライセンスファイルの内容はこの資料では確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/mingzi206/status/2119632905983107165"]
fetched_at: "2026-11-23T01:24:26.063369+00:00"
---

# DeepSeek Harness 用の可視化ワークフロープラグイン

> 出典の確認日時: 2026-11-23 01:23 UTC ～ 2026-11-23 01:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- キャンバス上でワークフローを作成・編集し、順序、並行、合流、条件分岐、ループ、回退を構成できます。モデルに自然言語で作成・編集させる機能、ファイル等のリソース指定、実行状態の表示、版管理、ワークフローのインポート・エクスポート、Skillへの書き出しがあります。トリガーは実験的機能です。

## 目的・背景

- READMEでは、モデルが実行する手順を見える形にし、人が内容を確認・編集できるようにする用途を説明しています。ワークフローは計画プロンプトにまとめられ、現在の会話のモデルが実行するとされています。

## 依存関係

- DeepSeek Harnessプラグインです。READMEはDeepSeek Harness 0.2.0、0.2.1、0.2.2と各プレビュー版への対応を記載しています。

## 実行条件

- Web版はNode.js 24.9以上が必要です。デスクトップ版はDeepSeek Harnessのプラグイン画面から導入し、再起動後に利用します。READMEによると、プラグイン自体に実行エンジンや追加サービスは含まれず、実行の調整と判断は現在の会話のモデルに委ねられます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版は `dsh plugin --profile web add @xiaoso/dsh-workflow-lite` の後に `dsh web` を実行します。デスクトップ版はプラグイン画面から `@xiaoso/dsh-workflow-lite` をインストールしてDeepSeek Harnessを再起動します。ワークフロータブで新規作成し、ステップと接続を編集して「実行」を選びます。

## 変更履歴

- 2026-12-05: 初回登録
