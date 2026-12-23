---
name: "ICT New York Killzone: HTF Bias + SMT Divergence + IFVG Retrace Strategy"
genre: "finance-quant"
url: "https://github.com/Rakeshks7/ict-ny-smt-ifvg-pine-v6"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はLuxAlgoのブラウザ・サーバー向けPineTS実行エンジンを紹介するが、対象READMEはTradingView用のICT売買戦略として説明している。 unverified。実用性・再現性は未確認。元投稿が紹介するPineTS実行エンジンと、対象READMEのTradingView用戦略は異なる。ブラウザ・サーバーでのPine Script実行機能は対象READMEでは確認できない。成績は作者報告で、拡張期間の取引は6件。手数料・スリッページの検証設定は不明。"
repo: "Rakeshks7/ict-ny-smt-ifvg-pine-v6"
stars: 8
forks: 3
open_issues: 0
size_kb: 129
language: "unknown"
created: "2026-10-18"
updated: "2026-10-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 12
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2134243721663467533"]
fetched_at: "2026-12-23T22:41:17.099477+00:00"
---

# ICT New York Killzone: HTF Bias + SMT Divergence + IFVG Retrace Strategy

## 出来ること

- READMEによると、時間帯、上位足の方向、相関銘柄とのSMTダイバージェンス、IFVGへの戻りを条件に売買をシミュレーションする。部分決済と残りのポジションのストップ調整を設定できる。

## 目的・背景

- ICTのニューヨーク市場開始時の手順をPine Scriptで表現した定量研究用の戦略。作者はEURUSDの5分足でのバックテストを報告している。将来の収益や実運用での再現性は確認されていない。

## 依存関係

- READMEはTradingView、対象銘柄の価格データ、SMT比較用の相関銘柄を前提としている。追加ライブラリはREADMEに記載されていない。

## 実行条件

- Pine Script v6。作者は1分、3分、5分足を案内している。標準設定は上位足60分、比較銘柄FX:GBPUSD、NY時間0935-1100。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewでOANDA:EURUSDまたはFX:EURUSDの5分足を開く。対象戦略の設定でHigher Timeframeを60、Correlated SMT SymbolをOANDA:GBPUSDまたはFX:GBPUSDにする。NY Killzone Entry Windowを0935-1100に設定し、バックテスト結果を確認する。READMEにはスクリプトを読み込む具体的な操作は記載されていない。

## 変更履歴

- 2026-12-23: 初回登録
