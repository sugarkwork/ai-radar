---
name: "DSH Noema"
genre: "agent-framework"
url: "https://github.com/ZSeven-W/dsh-noema"
repo: "ZSeven-W/dsh-noema"
license: "MIT"
stars: 150
forks: 10
open_issues: 0
size_kb: 4181
language: "TypeScript"
created: "2026-08-14"
updated: "2026-10-06"
archived: false
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:21:20.647401+00:00"
---

# DSH Noema

> 出典の確認日時: 2026-11-22 13:20 UTC ～ 2026-11-22 13:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DeepSeek HarnessにNoemaを接続し、セッションをまたいで保持するエージェント用メモリを提供する。READMEによると、メモリはMarkdownファイルとして保存され、セッション開始時の想起、全文検索、カタログ閲覧、関連メモリの探索、記憶の追加・レビュー・削除に対応する。また、CodexやClaude Codeなど10種類のAIコーディングツールのメモリファイルを取り込める。

## 目的・背景

- READMEでは、会話ごとにゼロから始めず、以前の知識を保持することを目的としている。記憶は調査可能なMarkdownファイルとして保存されると説明されている。

## 依存関係

- DeepSeek HarnessとNoemaの連携プラグイン。READMEによると、noema-mcp実行ファイルはプラットフォーム別の任意npmパッケージを通じて同梱される。独自にビルドする場合は、同梱されたnoemaサブモジュール内でRustのcargoを使う方法が記載されている。

## 実行条件

- README記載の導入手順は `dsh plugin --profile web add @zseven-w/dsh-noema@latest` に続いて `dsh web`。作者はDeepSeek Harness 0.2.0-rc.2でテストしたと記載している。サーバー設定から独自のnoema-mcp実行ファイルやコマンドを指定することもできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドを実行する: `dsh plugin --profile web add @zseven-w/dsh-noema@latest`、続けて `dsh web`。起動後、Settings → Noema Memoryでメモリ機能やサーバー設定を確認する。

## 変更履歴

- 2026-12-05: 初回登録
