---
name: "DSH OpenPencil"
genre: "agent-framework"
url: "https://github.com/ZSeven-W/dsh-openpencil"
repo: "ZSeven-W/dsh-openpencil"
license: "MIT"
stars: 263
language: "TypeScript"
created: "2026-08-12"
updated: "2026-11-10"
forks: 15
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 37
size_kb: 5735
archived: false
flags: ["unverified"]
risk_notes: "READMEにあるプレビュー、編集、トランザクション安全性などの説明は配布者の記述であり、独立した動作確認ではない。利用者向け機能の対応言語はREADMEから確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:20:30.174218+00:00"
---

# DSH OpenPencil

> 出典の確認日時: 2026-11-22 13:19 UTC ～ 2026-11-22 13:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、DeepSeek Harness（DSH）内からOpenPencilの実際の`.op`ドキュメントをプレビュー、確認、編集するプラグインと説明されています。複数フレームのプレビュー、キャンバスのパン・ズーム・フィット、編集可能なエディター、キャンバス生成・確認・修正などのAgent用ツールを備えるとしています。

## 目的・背景

- 画像を生成して返すのではなく、Agentが実際に編集できるデザインキャンバスを操作するため、DeepSeek HarnessとOpenPencilを接続します。

## 依存関係

- READMEの導入手順では、別パッケージのDeepSeek Harness（`@deepseek-ai/dsh`）にプラグイン（`@zseven-w/dsh-openpencil`）を追加します。機能説明ではOpenPencilのランタイムを使用するとしています。

## 実行条件

- README記載の通常導入手順は、DSHをインストールした後に`dsh plugin --profile web add @zseven-w/dsh-openpencil@latest`を実行し、`dsh web`でWebアプリを起動します。ローカル開発では`pnpm run build`後にリンクを追加し、DSHを再起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DSH未導入の場合は`npm install -g @deepseek-ai/dsh@latest`を実行し、続けて`dsh plugin --profile web add @zseven-w/dsh-openpencil@latest`、`dsh web`を実行します。

## 変更履歴

- 2026-12-05: 初回登録
