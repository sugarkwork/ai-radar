---
name: "B-Xtrender Multi-Timeframe"
genre: "finance-quant"
url: "https://github.com/kratos-stack/bxtrender-multi-timeframe"
repo: "kratos-stack/bxtrender-multi-timeframe"
license: "MIT"
stars: 4
language: "unknown"
created: "2025-08-04"
updated: "2025-08-04"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はPine Script v6と主張するが、対象リポジトリのREADMEはv5と記載。 READMEが説明するシグナルの有効性や取引手法は独立検証されていない。投稿文のPine Script v6という主張はREADMEのv5表記と食い違う。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2132429121389043962"]
fetched_at: "2026-12-26T17:32:51.524267+00:00"
---

# B-Xtrender Multi-Timeframe

## 出来ること

- READMEによると、TradingView上で現在のチャート時間足から指定した時間足のB-Xtrenderを分析し、短期・長期のオシレーター、T3平滑化、反転シグナルを表示する。期間などのパラメータを変更できる。READMEは短期オシレーターをEMA差分のRSI、長期トレンドを単一EMAのRSIと説明している。シグナルの有効性や取引上の効果は独立検証されていない。

## 目的・背景

- READMEは、B-Xtrenderの原アルゴリズムをBharat Jhunjhunwala、TradingView実装を@Puppytherapyに帰属させ、このリポジトリの変更点を多時間足分析機能としている。

## 依存関係

- READMEに外部依存関係の明記はない。TradingViewのPine Editorでコードを貼り付けて利用する手順が記載されている。

## 実行条件

- READMEはPine Script v5と記載。チャート時間足と計算時間足を設定でき、例として1時間足チャートに4時間足の計算時間足を指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `src/b-xtrender-multi-timeframe.pine` のコードをコピーする。2. TradingViewのPine Editorに貼り付ける。3. 「Add to Chart」をクリックする。4. 設定で時間足とパラメータを調整する。

## 変更履歴

- 2026-12-26: 初回登録
