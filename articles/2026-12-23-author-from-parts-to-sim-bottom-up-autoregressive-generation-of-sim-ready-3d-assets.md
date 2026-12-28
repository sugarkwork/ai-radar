---
name: "From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets"
genre: "article"
url: "https://yinoqifu00.github.io/parts-to-sim/"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "実装コードはプロジェクトページで「Code coming soon」とされており、記載された生成手順や結果の再現性は独立確認していない。精度や実機試行の数値は著者らの報告。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137254687586025669"]
fetched_at: "2026-12-28T05:33:35.981971+00:00"
---

# From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

## テーマ

- 画像またはテキストを入力として、シミュレーション可能な関節付き3Dアセットを生成する研究。幾何パーツと、それらをまとめる剛体リンクを別階層で扱い、関節と物理属性も生成対象にする。

## 著者の主張

- 著者らによると、自己回帰モデルはレイアウト、パーツメッシュ、剛体リンク、関節（可動範囲や動力学を含む）を単一系列で生成し、USDおよびURDFへ出力できる。430K件のpart-aware assetと30K件のsimulation-ready assetで共同学習したと説明している。プロジェクトページではPartNet-Mobilityのテストにおける関節種別の正解率を92%、関節軸の平均誤差を3.4°と報告。また、生成アセット由来のシミュレーション軌跡で学習したロボット方策を実機で各タスク20回試し、ノートPCを12回閉じ、電子レンジを8回閉じ、7回開けたと記載している。

## 裏取り・注意点

- プロジェクトページとarXiv掲載論文で、研究の概要・データ規模・評価値・実機試行の記載を確認した。これらの性能値や実機結果は著者らの報告であり、独立実測ではない。プロジェクトページにはコードは公開準備中とあり、記載された手順の実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者プロジェクトページ: https://yinoqifu00.github.io/parts-to-sim/
arXiv論文（投稿日 2026-12-23）: https://arxiv.org/abs/2612.39800

## 変更履歴

- 2026-12-28: 初回登録
