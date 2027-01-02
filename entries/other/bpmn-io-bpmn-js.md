---
name: "bpmn-js"
genre: "other"
url: "https://github.com/bpmn-io/bpmn-js"
repo: "bpmn-io/bpmn-js"
license: "unknown"
stars: 9800
language: "JavaScript"
created: "2014-03-10"
updated: "2027-01-02"
forks: 1510
open_issues: 131
commits_30d: 25
commit_cadence: "daily"
commits_90d: 54
size_kb: 17321
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはREADMEに「bpmn.io license」とありますが、ライセンス本文の条件は添付資料に含まれていないため未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130188123770699949"]
fetched_at: "2027-01-02T03:14:29.469735+00:00"
---

# bpmn-js

## 出来ること

- 公式READMEによると、ブラウザーでBPMN 2.0図を表示・編集できます。BPMN 2.0 XMLを読み込み、図として描画する例が示されています。

## 目的・背景

- BPMN 2.0プロセス図をWebアプリ内で扱うためのJavaScriptツールキットです。

## 依存関係

- READMEでは、BPMN 2.0 XMLの読み書きにbpmn-moddle、図の描画と編集にdiagram-jsを使用すると説明されています。導入時は依存関係をインストールする手順として`npm install`が記載されています。

## 実行条件

- ブラウザー内で利用するライブラリです。READMEには、パッケージ済みライブラリを使う方法と、npm経由でNode.js形式のWebアプリに組み込む方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`new BpmnJS({ container: 'body' })`でインスタンスを作り、`await viewer.importXML(xml)`にBPMN 2.0 XMLを渡して読み込みます。エラーは`try/catch`で扱います。

## 変更履歴

- 2027-01-02: 初回登録
