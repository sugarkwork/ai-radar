---
name: "Pi / Oh My Pi 向けモジュラーTUI拡張 Zentui"
genre: "coding-agent"
url: "https://github.com/lmilojevicc/pi-zentui"
repo: "lmilojevicc/pi-zentui"
license: "MIT"
stars: 138
language: "TypeScript"
created: "2026-04-08"
updated: "2026-12-27"
forks: 54
open_issues: 3
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 59
size_kb: 13382
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125122377369432463"]
fetched_at: "2026-12-28T00:22:06.263829+00:00"
---

# Pi / Oh My Pi 向けモジュラーTUI拡張 Zentui

## 出来ること

- PiとOh My Piの端末UIをコンポーネント単位でカスタマイズする拡張。エディター、ユーザーメッセージ、思考表示（実験的）、進行中表示、ツール表示、フッターを個別に設定できます。READMEには複数の表示スタイルと、`/zentui` コマンドから各コンポーネントを設定できることが記載されています。

## 目的・背景

- Piの画面を一括で置き換えず、必要なUI部品だけを選んで変更できるようにするものです。各部品を独立して有効化・設定でき、残りは標準表示のまま使えます。

## 依存関係

- READMEではPiおよびOh My Pi向けの拡張として案内されています。Oh My Piでの利用には19.2.0以降が必要と記載されています。その他の依存関係は、ここで確認できたREADME本文からは特定できません。

## 実行条件

- PiではnpmまたはGit経由でインストールする手順がREADMEにあります。Oh My Piでは19.2.0以降が必要です。OSや実行環境の追加条件は、ここで確認できたREADME本文には記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piでnpmから導入する場合は `pi install npm:pi-zentui`、Gitから導入する場合は `pi install git:github.com/lmilojevicc/pi-zentui` を実行します。導入後、`/zentui` から各UIコンポーネントを設定します。

## 変更履歴

- 2026-12-28: 初回登録
