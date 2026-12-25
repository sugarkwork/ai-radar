---
name: "MInfoVisQA: A Multilingual Benchmark for Information-Rich Visual Question Answering"
genre: "eval"
url: "https://arxiv.org/abs/2611.21644"
published: "2026-10-14"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123438652349153502"]
fetched_at: "2026-12-25T03:55:40.511286+00:00"
---

# MInfoVisQA: A Multilingual Benchmark for Information-Rich Visual Question Answering

## テーマ

- 多言語のグラフ・表を読み取る視覚言語モデルの評価。数値と構造を維持してラベルを翻訳し、言語変更による回答精度の変化を調べる。

## 著者の主張

- 128件の元データから24言語、8,960件の質問応答構成を作成。画像内の言語と質問・回答の言語を揃えるLQAと、質問・回答の言語を固定して画像内の言語を変えるXQAで25モデルを評価した。著者の結果では、英語で質問した場合、全25モデルで非英語画像の平均精度が英語画像より低かった。LQAの平均精度がともに約80.4%の2モデルでも、言語間の精度差は7.8と20.3ポイントだった。

## 裏取り・注意点

- arXiv本文で評価設定と報告値を確認した。GPT-5.6-Lunaが同一数値の英語図でWinter、日本語図でAutumnと回答した例は著者の記録による。個別例から日本語全般の性能は判断できない。再現時には画像の数値・構造を保持し、言語別精度と平均精度を併記すると比較しやすい。翻訳や画像再構成の品質も結果に影響し得る。実験結果の独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文 https://arxiv.org/abs/2611.21644 ／ 本文 https://arxiv.org/html/2611.21644 。arXivの投稿履歴では2026年10月14日。

## 変更履歴

- 2026-12-25: 初回登録
