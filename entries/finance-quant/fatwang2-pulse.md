---
name: "Pulse"
genre: "finance-quant"
url: "https://github.com/fatwang2/Pulse"
repo: "fatwang2/Pulse"
license: "MIT"
stars: 125
language: "JavaScript"
created: "2026-07-08"
updated: "2026-11-16"
forks: 14
open_issues: 0
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 36519
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119568405422350359"]
fetched_at: "2026-11-22T15:24:39.031928+00:00"
---

# Pulse

> 出典の確認日時: 2026-11-22 15:23 UTC ～ 2026-11-22 15:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Pulseは株式・指数・暗号資産の価格を、macOSメニューバー、Claude Code、opencode、Herdr、Rex、Metrix.Bar、Omarchy、Raycastなどで確認する複数エディションを提供する。エディションごとにウォッチリスト、価格表示、チャート、検索などの機能がある。Pulse for Macは有料のクローズドソース版で、ポジション管理やP&L、MCPサーバーを含む。

## 目的・背景

- 相場情報を、作業中に使うメニューや開発ツール、ターミナル、デスクトップバーから参照できるようにするプロジェクト。READMEでは、オープンソース版はアカウントやAPIキーが不要と説明されている。株式・指数データにはYahoo Finance、暗号資産ペアにはBinanceの公開Spotデータを使うと記載されている。

## 依存関係

- エディションごとに異なる。READMEに明記された例では、Claude Code版はClaude Code 2.1.287以降とMods有効化が必要。Omarchy版はOmarchy 4とQuickshellが必要。ほかのエディションの条件は各ガイドを参照。

## 実行条件

- 実行環境はエディションによって異なる。Claude Code版はClaude CodeまたはClaude DesktopのCodeタブ、opencode版はopencode、Raycast版はRaycast向け。Pulse for MacはmacOS向けで、有料・30日間の全機能トライアル後に一回払いとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code版はREADME記載のコマンドでマーケットプレイスを追加し、プラグインをインストールする。再起動または`/reload-plugins`後、例として`/pulse add AAPL`または`/pulse add BTC/USDT`で銘柄を追加し、`/pulse`で管理する。別エディションはREADME内の各ガイドを参照。

## 変更履歴

- 2026-12-05: 初回登録
