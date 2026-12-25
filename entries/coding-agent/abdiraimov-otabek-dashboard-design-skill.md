---
name: "Dashboard Design"
genre: "coding-agent"
url: "https://github.com/abdiraimov-otabek/dashboard-design-skill"
repo: "abdiraimov-otabek/dashboard-design-skill"
stars: 1676
forks: 132
open_issues: 1
size_kb: 5284
language: "Shell"
created: "2026-10-20"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 23
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/naka_1717/status/2133457172386152943"]
fetched_at: "2026-12-25T06:23:41.306398+00:00"
---

# Dashboard Design

## 出来ること

- 分析・売上・運用・管理画面の指標選定、レイアウト提案、コンポーネントと状態の実装、スクリーンショットによる確認をエージェントに指示する。READMEでは8種類のレイアウトと10種類の用途別手順を紹介している。固定サンプルデータを使ったHTML例も掲載されている。

## 目的・背景

- 画面が答える質問を一つに絞り、主要指標と問題判定の数値条件を先に定義する設計を扱う。READMEでは問題箇所の色分けや説明のツールチップ化を例示している。

## 依存関係

- Claude Code向けのプラグイン導入手順が記載されている。README冒頭ではCodex、Gemini CLI、Cursor、Copilot、OpenCodeにも言及している。個別の必須パッケージやバージョン要件は取得済み範囲では確認できない。

## 実行条件

- 対象はWebとSwiftUI。作者の説明では、Webは3種類のブラウザー幅、SwiftUIはデバイスサイズ、最大Dynamic Type、ダークモードでスクリーンショットを確認する。OSや各ツールの最低バージョンは取得済み範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add abdiraimov-otabek/dashboard-design-skill`、続いて `/plugin install dashboard-design@dashboard-design-skill` を実行する。プロジェクトを開き、訪問者数・登録数・流入元別売上など必要な指標を指定して画面作成を依頼する。

## 変更履歴

- 2026-12-25: 初回登録
