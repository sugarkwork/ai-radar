---
name: "pi-oracle"
genre: "coding-agent"
url: "https://github.com/fitchmultz/pi-oracle"
repo: "fitchmultz/pi-oracle"
license: "MIT"
stars: 40
language: "TypeScript"
created: "2026-04-02"
updated: "2026-12-28"
forks: 14
open_issues: 0
commits_30d: 65
commit_cadence: "daily"
commits_90d: 100
size_kb: 2166
archived: false
flags: ["unverified"]
risk_notes: "選択したプロジェクトファイルは利用先のWebサイトへアップロードされる。README記載の圧縮アップロード上限はChatGPT 512 MiB、Grok 150 MiB。利用可能なプランや選択肢はアカウントと各サービスの条件に依存する。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130920617876562180"]
fetched_at: "2026-12-28T05:21:57.954533+00:00"
---

# pi-oracle

## 出来ること

- PiからChatGPTまたはGrokにプロジェクトについて質問し、回答を待つ間も作業を続けられる。回答とダウンロード可能なファイルを保存し、Piのセッションに通知する。到着した回答に同じ会話内で追加質問できる。

## 目的・背景

- Piの作業中にChatGPTまたはGrokへプロジェクトの文脈を渡して質問し、返答後にPiで作業を続ける用途。READMEによると、依頼時にレビュー対象のファイルを指定できる。

## 依存関係

- Node.js `>=24.22.3 <25 || >=26.13.1`、Pi 1.9以降、ChatGPTまたはGrokのアカウント、サインイン用のデスクトップブラウザーが必要。ChromeまたはChromiumを検出できない場合はChrome for TestingをインストールするとREADMEに記載。

## 実行条件

- Apple Silicon搭載macOSとLinuxは積極的にテストされている。Windows（win32）はベストエフォート対応で、CIではテストされていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-oracle` を実行する。2. Piを起動し、`/oracle-auth chatgpt` または `/oracle-auth grok` でブラウザーからサインインする。3. Piで `/oracle Ask ChatGPT to review the CSV export code and its tests. Which edge cases are missing?` のように依頼する。返答後、ジョブIDを使って `/oracle-followup <job-id> Write a regression test for the first case.` のように追加質問できる。

## 変更履歴

- 2026-12-28: 初回登録
