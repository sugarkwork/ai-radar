---
name: "Inngest"
genre: "agent-framework"
url: "https://github.com/inngest/inngest"
repo: "inngest/inngest"
license: "unknown"
stars: 6153
language: "Go"
created: "2021-06-07"
updated: "2026-12-26"
forks: 423
open_issues: 281
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 541533
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能を説明する公式資料であり、ここに記した効果は独立した実機検証結果ではない。リポジトリのライセンスは取得済み情報でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136819507733598261"]
fetched_at: "2026-12-26T14:23:48.943875+00:00"
---

# Inngest

## 出来ること

- イベント、Cronスケジュール、Webhookをトリガーに durable functions を実行する。関数内の steps は失敗時の自動リトライを構成でき、同時実行数やレート制御などのフロー制御も設定できる。READMEの説明に基づく機能紹介で、独立した性能・信頼性の検証ではない。

## 目的・背景

- キュー、状態管理、スケジューリングを組み合わせた信頼性のあるバックグラウンド処理やワークフローを、インフラを直接扱わずに開発するための基盤として説明されている。

## 依存関係

- READMEは言語SDKとしてTypeScript/JavaScript、Python、Go、Kotlin/Javaを案内している。個々のSDKの依存パッケージ一覧はこのREADME抜粋では確認できない。

## 実行条件

- ローカル開発ではCLIから `npx inngest-cli@latest dev` を実行する手順がREADMEにある。関数をデプロイしてInngest Platformまたはself-hosted Inngest serverと同期する構成も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応する言語SDKで関数を作成する。2. プロジェクトで `npx inngest-cli@latest dev` を実行する。3. READMEが案内するNext.js、Node.js、Pythonのクイックスタートに従ってアプリと接続する。

## 変更履歴

- 2026-12-26: 初回登録
