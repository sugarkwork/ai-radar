---
name: "Advancing chip design with OpenAI models"
genre: "article"
url: "https://openai.com/index/advancing-chip-design-with-our-models/"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "AMDの最大14% PPA改善、Jalapeñoの面積削減とシリコン検証、作業期間に関する記述はOpenAI記事での報告。独立した測定資料や検証データはこの記事内では提示されておらず、独立確認は未実施。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2123112621331382733"]
fetched_at: "2026-12-24T06:53:52.381824+00:00"
---

# Advancing chip design with OpenAI models

## テーマ

- OpenAIモデルを用いたRTL最適化とチップ設計評価についての技術記事。Jalapeñoの演算ブロック、AMDとの協業、オープンソースRISC-Vコアを使った評価を扱う。

## 著者の主張

- OpenAIは、Jalapeñoのベクトル・行列演算ブロックでモデルが提案した変更により、標準セル面積をそれぞれ約13%、約10%削減したと推定し、最適化はシリコン立ち上げ時に検証されたと述べる。AMDとの協業では、旗艦GPU IPの高度に最適化された基準設計に対して最大14%のPPA改善を得たと報告し、一部変更は製造に送付された設計に含まれ、他の変更は将来版向けの設計ファイルに追加されたとしている。また、次世代旗艦CPUの主要ブロックでも単一桁%のPPA改善をAMDが確認したと記載。OpenAIはこれらを同社側の報告として提示している。

## 裏取り・注意点

- 記事では、モデルがSystemVerilog RTLを書き換え、Synopsysツールで機能保持を確認し、電力・性能・面積のトレードオフを評価したと説明する。RISC-V評価ではPicoRV32とIbexを使用し、シミュレーションの正当性チェック、面積上限、非公開ワークロード、Yosysによる最大クロック周波数推定などの方法を記載。仕様からコアを設計する評価では元設計の一部機能を省略でき、物理合成後のタイミング確認も行っていないため、本番設計の代表性には限界があると記事自身が指摘する。AMD・Jalapeñoの結果について独立した資料や生データはこの記事内では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI公式記事「Advancing chip design with OpenAI models」。記事に記載された技術手順と結果を紹介するナレッジ記事であり、結果の独立再現・実用性を確認したものではない。

## 変更履歴

- 2026-12-24: 初回登録
