---
name: "pi-guardrails"
genre: "coding-agent"
url: "https://github.com/aliou/pi-guardrails"
repo: "aliou/pi-guardrails"
license: "unknown"
stars: 327
language: "TypeScript"
created: "2026-02-18"
updated: "2026-12-16"
forks: 45
open_issues: 12
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 62
size_kb: 608
archived: false
flags: ["unverified"]
risk_notes: "作者はGuardrailsがサンドボックスではなく、安全性を保証しないと明記しています。ルールの追加・保守が必要です。READMEの機能説明に対する独立した動作検証は行っていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132007735478632486"]
fetched_at: "2026-12-27T05:08:39.627042+00:00"
---

# pi-guardrails

## 出来ること

- READMEによると、Pi拡張4種を収録。guardrailsは保護対象ファイルのポリシーや設定、path-accessはワークスペース外のパスへの読み書き、permission-gateは危険なBashコマンドの検出と許可・拒否を扱います。herdrはHerdrのPi連携が有効な場合に承認待ちを通知します。コマンド置換・プロセス置換内のチェックにも対応すると作者は説明しています。

## 目的・背景

- Piエージェントが秘密情報を読んだり、保護ファイルを書き換えたり、ワークスペース外へアクセスしたり、危険なコマンドを誤って実行したりする可能性を減らすための、設定可能な安全チェックを提供します。作者はサンドボックスではなく安全性を保証しないと明記しています。

## 依存関係

- Pi向け拡張パッケージです。READMEのインストール例は `pi install npm:@aliou/pi-guardrails`。追加の依存関係はREADMEに記載がありません。

## 実行条件

- READMEにはOSやバージョンの指定がありません。インストール後、初回設定は `/guardrails:onboarding`、設定変更は `/guardrails:settings` から行えます。プロジェクト設定を有効にするには、そのフォルダーをPiで信頼し、再起動する必要があると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@aliou/pi-guardrails` でインストール。2. Piで `/guardrails:onboarding` を実行して初期設定。3. `/guardrails:settings` で設定を調整。必要に応じて `/guardrails:examples` からポリシーやコマンドのプリセットを追加します。いずれもREADME掲載の手順で、独立した実行確認はしていません。

## 変更履歴

- 2026-12-27: 初回登録
