---
name: "Ghost Days / Proea Indicators"
genre: "finance-quant"
url: "https://github.com/srarr/proea-indicators"
flags: ["unverified"]
risk_notes: "元投稿のICT Sweep MSS FVG、Pine Script v6、未来データ切替機能は添付READMEでは確認できない。READMEはGhost Daysを説明している。READMEのMIT表記とGitHubメタデータのMPL-2.0表記に差があり、適用範囲は不明。確率や検証結果は著者の報告。"
repo: "srarr/proea-indicators"
stars: 6
forks: 4
open_issues: 0
size_kb: 29218
language: "JavaScript"
created: "2026-10-27"
updated: "2026-12-23"
archived: false
license: "MPL-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2134600950652584434"]
fetched_at: "2026-12-23T22:40:20.778601+00:00"
---

# Ghost Days / Proea Indicators

## 出来ること

- 過去の日中価格を使い、指定したエントリー・損切り・利確のうち、どちらの決済水準に先に到達したかを集計する。時間帯別の比較や自身の価格データの読み込みが可能と著者は説明している。

## 目的・背景

- 日中の残り時間を考慮し、取引設定の成績を偶然の基準と比較する。著者は暗号資産の過去データによる検証を報告している。取引コストを含む収益性や実取引での有効性は保証されない。

## 依存関係

- ブラウザー版とオフラインHTML版が案内されている。研究用スクリプトの実行例にはNode.jsを使用する。その他の依存関係は不明。

## 実行条件

- Web版は無料・アカウント不要・インストール不要と記載。独自データには62日以上のチャート出力を使用する。TradingView、MetaTrader、NinjaTrader、Sierra Chartの出力に対応すると著者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Put your own trade on it」からGhost Daysを開く。エントリー、損切り、利確を設定し、先に到達する水準の頻度を見る。独自銘柄では62日以上のチャート出力を読み込む。研究の再集計例は `node ghost-days/study.mjs`。

## 変更履歴

- 2026-12-23: 初回登録
