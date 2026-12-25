---
name: "FVG Validated Order Blocks"
genre: "finance-quant"
url: "https://github.com/0xSHAK1B/FVG-VALIDATED-ORDER-BLOCKS"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は同花順公式の金融データAPI、Python SDK、MCP対応を主張するが、指定リポジトリのREADMEはTradingView Pine Script v5の指標と明記している。 元投稿は同花順のFinancial-APIを紹介しているが、指定リポジトリはTradingView用Pine Script指標。対象の同一性は確認できず、投稿のAPI・SDK・MCP対応は本件に適用できない。売買成績や収益性の検証条件はREADMEに記載されていない。"
repo: "0xSHAK1B/FVG-VALIDATED-ORDER-BLOCKS"
stars: 15
forks: 3
open_issues: 0
size_kb: 29
language: "unknown"
created: "2026-06-26"
updated: "2026-06-26"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2123581508443382023"]
fetched_at: "2026-12-25T07:28:45.397763+00:00"
---

# FVG Validated Order Blocks

## 出来ること

- FVGの起点となる足をオーダーブロックとして表示する。スイング直後の最初のFVGを使う方式と、構造のブレイク（BOS）確定後に探す方式を選べる。無効化条件は終値通過、ヒゲ接触、50%接触から選択できる。

## 目的・背景

- 作者は、値動きの起点にあるFVGを優先し、途中の二次的なギャップを除外する設計と説明している。チャート分析用の指標で、将来の成績は保証されない。

## 依存関係

- READMEではTradingViewとPine Editorを使用する。追加の外部依存関係は記載されていない。

## 実行条件

- Pine Script v5。作者は月足・週足では変位フィルターを約1.5～3 ATRに上げる設定を提案している。バー確定時のみ更新する設定もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TradingViewで新しいチャートを開き、Pine EditorにFVG-Validated-Order-Blocks.pineの内容を貼り付け、Add to chartを選ぶ。Swing Pivot Lengthと無効化条件を調整する。

## 変更履歴

- 2026-12-25: 初回登録
