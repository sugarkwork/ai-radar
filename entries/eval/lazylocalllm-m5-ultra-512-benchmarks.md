---
name: "M5 Ultra benchmarks"
genre: "eval"
url: "https://github.com/LazyLocalLLM/m5-ultra-512-benchmarks"
repo: "LazyLocalLLM/m5-ultra-512-benchmarks"
license: "unknown"
stars: 44
language: "Python"
created: "2026-11-18"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 81
commit_cadence: "daily"
commits_90d: 100
size_kb: 13659
archived: false
flags: ["unverified"]
risk_notes: "速度は作者が1台のMacで測定した値です。READMEには独立した再測定を行っていない品質指標もあると記載されています。別環境での再現性や、計測結果の独立検証は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2133035898136567821"]
fetched_at: "2026-12-26T05:42:51.807791+00:00"
---

# M5 Ultra benchmarks

## 出来ること

- Mac Studio M5 Ultra 512 GB上で作者が計測したローカルAIモデルの速度や設定をまとめています。比較表にはモデルごとの計測値があり、個別のfindingフォルダにはレポート、チャート、生データが置かれるとREADMEに記載されています。

## 目的・背景

- 作者は学習目的で自身のMac Studioを使って計測しており、各数値の根拠を読者が確認できるよう、計測結果ごとの資料と生データを公開しています。

## 依存関係

- READMEに記載なし。

## 実行条件

- READMEに記載された計測環境はMac Studio M5 Ultra 512 GB、1ユーザーです。掲載される速度指標はtok/sで、計測条件やエンジンのリリースによって比較可能な範囲が異なると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのbenchmark_summaryからsummary.csvを開いてモデル名、エンジン、計測種別で絞り込みます。各行のfindingリンクから計測条件、レポート、チャート、生データを確認できます。

## 変更履歴

- 2026-12-26: 初回登録
