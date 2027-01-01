---
name: "ARCStage"
genre: "finance-quant"
url: "https://github.com/himaghnamedhi/ARCStage"
repo: "himaghnamedhi/ARCStage"
license: "MIT"
stars: 9
language: "unknown"
created: "2026-03-16"
updated: "2026-03-16"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 17
archived: false
flags: ["unverified"]
risk_notes: "READMEにバックテスト期間、手数料、検証条件、独立した性能評価の記載はない。売買成績や予測性能は確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/_zheergen/status/2138590740590825504"]
fetched_at: "2027-01-01T08:01:39.291510+00:00"
---

# ARCStage

## 出来ること

- 作者のREADMEによると、TradingView向けのPine Script v5指標。30週単純移動平均（SMA）の傾きと価格位置を用いて4段階を色分けし、収縮ゾーンの検出、ゾーン境界線、BO（上抜け）・BD（下抜け）マーカーを表示する。READMEにはStage 2 Strongも別色で示すとある。これらはREADMEに記載された機能説明であり、相場予測や収益性の独立検証を示すものではない。

## 目的・背景

- READMEはStan Weinsteinのステージ分析を基礎とし、30週SMAの傾きと価格のSMAに対する位置から市場サイクルを分類すると説明している。作者は週足を推奨している。

## 依存関係

- READMEが示す利用先はTradingViewのPine Script Editor。指標コードはリポジトリ内の `ARCStage.pine` からコピーする手順。READMEに追加の依存関係の記載はない。

## 実行条件

- READMEではPine Script v5とTradingViewを対象としている。推奨時間足は週足（SMA Length 30）。日足では150、月足では7を設定する推奨表も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewでチャートを開き、Pine Script Editorにリポジトリの `ARCStage.pine` の全コードを貼り付け、Save、Add to chartの順に操作する。READMEは追加後に週足へ切り替えることを推奨している。

## 変更履歴

- 2027-01-01: 初回登録
