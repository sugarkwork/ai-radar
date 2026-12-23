---
name: "HftBacktest"
genre: "finance-quant"
url: "https://github.com/nkaz001/hftbacktest"
flags: ["unverified"]
risk_notes: "バックテストの再現性や実取引との一致は独立検証していない。対象期間、手数料を含む検証条件、収益実績は添付READMEからは確定できない。ライブ取引機能はREADMEによればRust限定。"
repo: "nkaz001/hftbacktest"
stars: 5266
forks: 1001
open_issues: 27
size_kb: 155215
language: "Rust"
created: "2022-08-25"
updated: "2025-12-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:03:58.098062+00:00"
---

# HftBacktest

## 出来ること

- READMEでは、Level-2・Level-3データからの板再構築、配信・注文遅延や注文キュー位置を考慮した約定シミュレーション、複数資産・取引所のバックテストを説明している。Rust版にはBinance FuturesとBybit向けのライブ取引ボット展開機能も記載されている。

## 目的・背景

- 市場データを再生して高頻度取引やマーケットメイキング戦略を研究するための基盤。作者は同一期間のライブ取引結果とバックテスト結果を照合し、約定再現の差を把握する重要性を説明している。

## 依存関係

- READMEではPythonのNumba JIT利用を明記。その他の依存パッケージの詳細は添付READMEでは確認できない。

## 実行条件

- READMEのPython要件は3.11以上。板・約定データを用意する必要がある。OS別の対応条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上の環境で `pip install hftbacktest` を実行する。開発版は `git clone https://github.com/nkaz001/hftbacktest` で取得できる。READMEが案内するData PreparationとGetting Startedを参照し、データを準備してバックテストを構成する。導入・実行は未検証。

## 変更履歴

- 2026-12-23: 初回登録
