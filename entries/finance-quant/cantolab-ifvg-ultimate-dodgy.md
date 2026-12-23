---
name: "IFVG Ultimate+"
genre: "finance-quant"
url: "https://github.com/cantolab/IFVG-Ultimate-Dodgy"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はSMT跨市場背離への対応を述べるが、対象READMEではSMTを実装しなかったと明記している。 確認結果（公式READMEとの相違）: 元投稿の名称・作者はFractal Ultra Pro／AlphaCoreICT。対象READMEの名称・作者表記はIFVG Ultimate+／Canto Lab。 unverified。実用性・再現性は未確認。元投稿のFractal Ultra Pro／AlphaCoreICTとREADMEのIFVG Ultimate+／Canto Labは一致しない。READMEはSMTを実装していないと明記。作者のライセンス記述には販売禁止の要望があり、MIT表記との関係は不明。 GitHub APIでライセンスを確認できていません。"
repo: "cantolab/IFVG-Ultimate-Dodgy"
stars: 74
forks: 32
open_issues: 0
size_kb: 20
language: "unknown"
created: "2026-08-20"
updated: "2026-08-21"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2133935328381825457"]
fetched_at: "2026-12-23T22:39:09.172906+00:00"
---

# IFVG Ultimate+

## 出来ること

- READMEによると、IFVG検出、方向バイアスのフィルター、高時間足の流動性スイープ検出、損切り位置の設定、建値追跡、リスクリワード比による目標投影、セッション別アラートに対応する。SMTは実装されていない。収益性を示す独立検証は確認できない。

## 目的・背景

- 作者は既存のIFVG指標の挙動を検討するために実装を公開したと説明している。無効化されたセットアップを表示する設定や履歴深度の変更を案内している。作者は戦略をそのまま取引に使うことを推奨していない。

## 依存関係

- TradingViewのPine Editorを使用する。追加ライブラリの要否はREADMEに記載されていない。

## 実行条件

- TradingViewで新しいインジケーターを作成し、Pineコードを貼り付けてチャートに追加する。Pineのバージョン、対応OS、必要な契約プランは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. TradingViewのPine Editorを開く。
2. 新しいインジケーターを作成する。
3. ifvgUltimatePlus.pineの内容を貼り付ける。
4. 保存してチャートに追加する。
5. 作者の案内に従い、無効化されたセットアップの表示と履歴深度を調整する。

## 変更履歴

- 2026-12-23: 初回登録
