---
name: "last-mile"
genre: "coding-agent"
url: "https://github.com/AnimaEcho/last-mile"
repo: "AnimaEcho/last-mile"
license: "CC-BY-4.0"
language: "JavaScript"
archived: false
stars: 98
forks: 2
open_issues: 1
size_kb: 577
created: "2026-12-02"
updated: "2026-12-09"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130263746555556219"]
fetched_at: "2027-01-02T02:11:25.026312+00:00"
---

# last-mile

## 出来ること

- 見た目が決まっている画面を描画・計測し、手作業で6つの確認工程を進め、見つけた点を一度に一つずつ修正するエージェントスキル。HTML/CSSで構成されたWebページを対象とし、SwiftUI向けのノートも含みます。付属の監査スクリプトはデスクトップ幅とモバイル幅でページを検査します。

## 目的・背景

- スクリーンショットでは分かりにくいフォーム送信、読み込み時のレイアウト移動、タップ領域、入れ子の角丸などを確認し、画面の使い勝手に関する問題を見つけて修正するためのスキルです。

## 依存関係

- 監査スクリプトの実行にはPlaywrightが必要です。Playwrightがない場合、スキルは同じ確認項目を手作業で進めます。

## 実行条件

- README記載の監査スクリプト例はNode.jsで実行します。対象はURLまたはローカルHTMLファイルで、`--mobile`、`--json`、`--strict`オプションがあります。ページを通常状態、reduced motion有効、画像読み込みを遅延した状態で計3回読み込みます。クリック、入力、送信は行いません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Codexでは`skills/last-mile`をスキルフォルダへコピーします。監査スクリプトを使う場合は対象プロジェクトにPlaywrightを導入し、`node skills/last-mile/scripts/audit.mjs https://example.com`または`node skills/last-mile/scripts/audit.mjs page.html --mobile`を実行します。スキルにはレビューのみを依頼することも、修正を依頼することもできます。

## 変更履歴

- 2027-01-02: 初回登録
