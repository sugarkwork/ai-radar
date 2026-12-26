---
name: "VOB"
genre: "finance-quant"
url: "https://github.com/AlphaCoreICT/VOB"
repo: "AlphaCoreICT/VOB"
license: "unknown"
stars: 84
language: "unknown"
created: "2026-12-03"
updated: "2026-12-19"
forks: 18
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "注文ブロックの買い・売り出来高分類は、READMEの説明では各ローソク足の方向から推定するもので、実際の逐次注文フローではない。README末尾は途中で切れている。ライセンスは確認できず、利用・再配布条件は不明。売買ワークフローの記述は作者の説明であり、独立した有効性検証は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2132794437030039699"]
fetched_at: "2026-12-26T09:45:20.731107+00:00"
---

# VOB

## 出来ること

- TradingView上のチャートに、出来高付き注文ブロック、FVG/VI/OGギャップ、Premium/Discountのディーリングレンジを表示するPine Script v6インジケーター。注文ブロックはピボットと終値の構造ブレイクを使って検出し、起点からブレイクまでの出来高を合計する。ローソク足が陽線または同値なら買い出来高、そうでなければ売り出来高に分類し、比率とゾーン内バーを表示する。FVG/VI/OGは確定足で検出し、ギャップの種類や緩和条件を設定できる。Premium/Discountは指定期間の高値・安値から計算し、均衡線やゾーンを描画する。4種類の確定足アラート条件を定義。買い・売り出来高比率はローソク足方向による推定であり、実際の注文フロー計測ではない（README記載）。

## 目的・背景

- SMC/ICT系の市場構造表示と出来高指標を一つのチャート上で扱う用途としてREADMEが説明している。READMEの実践ワークフローにはPremium/Discountや注文ブロックとギャップの重なりを使う例があるが、その売買判断の有効性を示す独立検証は確認していない。

## 依存関係

- READMEに記載された実装言語・バージョンはTradingView Pine Script v6。追加依存関係の記載は確認できない。

## 実行条件

- TradingViewのチャートを開き、Pine Editorにスクリプト全文を貼り付けて保存し、チャートに追加する手順がREADMEに記載されている。TradingViewアカウント要件やプラン別の利用条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewでチャートを開き、Pine Editorにスクリプト全文を貼り付けてSaveし、Add to chartを選ぶ。設定画面で注文ブロック、ギャップ、Premium/Discountの各モジュールを調整する。アラートはAlertからVOBと4つの条件のいずれかを選び、READMEは確定足に合わせてOnce Per Bar Closeを指定するよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
