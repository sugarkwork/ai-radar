---
name: "Excursion Probability Levels"
genre: "finance-quant"
url: "https://github.com/NQ-stats-MX/excursion-probability-levels"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はPython・Polars・Rustによる因子研究と多空バックテストの基盤と説明するが、対象READMEはTradingView用Pine Script v6の到達確率指標と明記している。 元投稿はAlphaPurifyというPython量化研究基盤を紹介しており、確認済みidentityのリポジトリとは内容が異なる。元投稿の処理速度、バックテスト、收益帰属などの主張は本リポジトリに適用できない。以下は添付READMEに基づく。"
repo: "NQ-stats-MX/excursion-probability-levels"
stars: 24
forks: 9
open_issues: 0
size_kb: 13
language: "unknown"
created: "2026-11-25"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2133368864822202750"]
fetched_at: "2026-12-25T07:58:05.956604+00:00"
---

# Excursion Probability Levels

## 出来ること

- TradingViewのチャートに、セッション終了までに価格が各水準へ到達する確率に基づいたラインを表示する。始値基準の固定水準、期待最大変動幅、任意のローリング水準、到達確率ラベル、当日高値・安値の更新確率、過去の到達率とモデル確率の比較表を利用できるとREADMEは説明する。

## 目的・背景

- 終値が水準を超える確率と、途中で一度でも水準に触れる確率を区別する。READMEではドリフトのない拡散モデルと反射原理を用い、残存分散から到達確率に対応する水準を計算する。日中の分散形状は過去のバーから推定する。実市場の急変やトレンドは仮定から外れるため、READMEは単独の売買シグナルとしての使用を推奨していない。

## 依存関係

- TradingViewとPine Script v6を使用する。インプライド・ボラティリティによる調整は既定で有効。対応指数がない場合はScale by implied volを無効にし、実現変動のプロファイルを使用する。

## 実行条件

- READMEは1～15分足を推奨し、対象セッション外のバーがあるチャートと最低2回の完了済みセッションを必要条件としている。既定セッションは0930-1600、タイムゾーンはAmerica/New_York。モデルはジャンプやトレンドを扱わず、時間足変更時には分散プロファイルが再構築される。較正表はチャートに読み込まれた履歴に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. TradingViewのPine Editorを開く。
2. ExcursionProbabilityLevels.pineの内容を貼り付ける。
3. Add to chartを選択する。
4. セッション外のバーを含む日中足に切り替える。NQ/MNQでは拡張時間を有効にする例がある。
5. 必要に応じて対象指数に合わせてImplied vol symbolを設定し、Calibration tableでモデル確率と過去の到達率を比較する。

## 変更履歴

- 2026-12-25: 初回登録
