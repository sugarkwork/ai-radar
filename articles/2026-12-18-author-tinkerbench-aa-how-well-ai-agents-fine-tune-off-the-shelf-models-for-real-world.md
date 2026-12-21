---
name: "TinkerBench-AA: how well AI agents fine-tune off-the-shelf models for real-world tasks"
genre: "eval"
url: "https://artificialanalysis.ai/articles/tinkerbench-aa"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "結果とSVG再構成の事例は記事著者 Artificial Analysis の説明・評価報告。記事の記述を独立に再現・検証したものではない。記事が説明する独自ハーネスの結果は Thinking Machines の結果と直接比較できない。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/OLDPANN/status/2134810640086908990"]
fetched_at: "2026-12-21T05:42:30.331681+00:00"
---

# TinkerBench-AA: how well AI agents fine-tune off-the-shelf models for real-world tasks

## テーマ

- AIエージェントが既製の小型モデルを選び、Tinkerで微調整して実タスク向けモデルを作る能力を評価する TinkerBench-AA の紹介記事。評価の仕組み、結果の見方、エージェントの選択傾向を説明し、SVG再構成タスクでの作業例を示す。

## 著者の主張

- Artificial Analysis は、各タスクでエージェントに Tinker の計算予算250ドルを与え、20タスク（公開10・非公開10）でベースモデル選択と微調整を行わせたと説明する。Pareto Lift Score は微調整後のモデルが品質・推論コストのパレート境界をどれだけ押し広げたかを表し、0は開始モデルから改善なし、100はタスク上限の品質をタスクのコスト上限の1000分の1で達成する場合とする。記事のローンチ時集計では GPT-6.3 Astra (max) が30.5、Claude Fable 5.2 (max) が27.2、Gemini 4 Neon (xhigh) が23.4。Astraが微調整したモデルは開始点より平均約25品質ポイント高く、実行費用は約25分の1だったと報告する。SVG再構成の例では、合成の正解SVGと以前のチェックポイントを使った学習データを作り、最良チェックポイントを追加微調整して提出する過程を記述。約10時間の実行で、開始モデルに比べSVG品質が62%高く、コストは約20分の1になったと述べる。

## 裏取り・注意点

- 記事は評価の概要と具体例を提供するナレッジ記事であり、配布物や実行手順書ではない。スコアや改善値は記事著者の評価結果・分析として扱う。Artificial Analysis の独自ハーネスによる結果は Thinking Machines 側の結果と直接比較できないと、同社の評価ページが説明している。投稿文の「26ポイント・26倍」は記事の要約値（平均約25ポイント・約25倍）とは一致しないため、本文では記事の値に合わせた。SVG例の62%・約20倍は記事内の著者報告で、独立実測としては確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Artificial Analysis の記事「TinkerBench-AA: how well AI agents fine-tune off-the-shelf models for real-world tasks」。評価の独立実施やThinking Machines側の結果との比較制限は Artificial Analysis の TinkerBench-AA 評価ページも参照。

## 変更履歴

- 2026-12-21: 初回登録
