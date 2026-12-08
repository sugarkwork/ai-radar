---
name: "Lighthouse"
genre: "eval"
url: "https://github.com/GoogleChrome/lighthouse"
repo: "GoogleChrome/lighthouse"
license: "Apache-2.0"
stars: 31338
language: "JavaScript"
created: "2016-03-08"
updated: "2026-12-08"
forks: 9816
open_issues: 424
commits_30d: 84
commit_cadence: "daily"
commits_90d: 100
size_kb: 374602
archived: false
flags: []
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2121011405646381129"]
fetched_at: "2026-12-08T17:46:56.393086+00:00"
---

# Lighthouse

## 出来ること

- 公式READMEによると、Lighthouseはウェブアプリやウェブページを分析し、パフォーマンス指標と開発上のベストプラクティスに関する情報を収集します。CLIではperformance、accessibility、best-practices、SEOカテゴリの監査を指定できます。

## 目的・背景

- ウェブページのパフォーマンス指標と開発上のベストプラクティスを調べるツールとして、READMEで紹介されています。

## 依存関係

- Node CLIの実行にはNode 22（LTS）以降が必要です。Chrome DevTools経由で使う手順ではChromeのインストールが必要です。

## 実行条件

- README記載のNode CLIは、Node 22（LTS）以降を必要とします。DevToolsから使う場合はChromeをインストールします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node CLIの場合、`npm install -g lighthouse` を実行し、続けて `lighthouse https://airhorner.com/` を実行します。既定ではHTMLレポートが出力されます。Chrome DevToolsの場合は、DevToolsのLighthouseパネルを開いて「Generate report」を選択します。

## 変更履歴

- 2026-12-08: 初回登録
