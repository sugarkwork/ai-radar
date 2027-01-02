---
name: "pi-lens"
genre: "coding-agent"
url: "https://github.com/apmantza/pi-lens"
repo: "apmantza/pi-lens"
license: "MIT"
stars: 574
language: "TypeScript"
created: "2026-03-22"
updated: "2027-01-02"
forks: 167
open_issues: 107
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 456474
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139325828744032354"]
fetched_at: "2027-01-02T12:19:09.125455+00:00"
---

# pi-lens

## 出来ること

- pi-lensはpi coding agent向けの拡張です。編集後に言語サーバー、リンター、型チェッカーなどの診断を返し、ブロッカーには該当行を示します。READMEでは、安全なフォーマットと自動修正、構造ルール、コードナビゲーション、診断の状態確認やスキャン機能も説明されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- コーディングエージェントがコードを編集する際に、言語を考慮したフィードバックを得られるようにする拡張として紹介されています。ほかのホスト向けに実験的なMCPサーバーも用意されています。

## 依存関係

- Node.js 22.19.0以上とpi host 1.8.0以上が必要です。言語サーバーや一部リンターはプロジェクト設定なしでも起動しますが、ツールによってはプロジェクト設定が必要です。プロジェクト内バイナリやプロジェクトコードを実行する検査は、piがプロジェクトを信頼している場合に限り実行されます。

## 実行条件

- README記載の対応条件はNode.js >=22.19.0、pi host 1.8.0以上です。古いpiではターン終了時の診断がエージェントに渡らない場合があります。プロジェクト未信頼時は言語サーバー、プロジェクトコードを実行し得るリンター等、ツールのインストールや一部検査が無効です。pnpm 12ではgit installがビルドを飛ばして成功終了する一方、piが拡張を読み込めないとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pi上で `pi install npm:pi-lens` を実行してインストールします。git経由の場合は `pi install git:github.com/apmantza/pi-lens` がREADMEに記載されています。

## 変更履歴

- 2027-01-02: 初回登録
