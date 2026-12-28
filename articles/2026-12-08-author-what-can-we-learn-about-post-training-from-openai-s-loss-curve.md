---
name: "What Can We Learn About Post-training From OpenAI’s Loss Curve?"
genre: "article"
url: "https://sebastianraschka.com/blog/2026/openai-pretraining-loss-vs-benchmark-scores.html"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "記事中の図と比較は著者による分析であり、独立した再現・検証は確認していない。著者自身もlog-perplexityとProgress Indexが非線形に関係し得ると注意している。記事の「o1-previewでの変化」や事前学習の寄与に関する読み取りは著者の観察・見解として扱う。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130982029353242951"]
fetched_at: "2026-12-28T02:25:55.204584+00:00"
---

# What Can We Learn About Post-training From OpenAI’s Loss Curve?

## テーマ

- 事前学習時のheld-out code上のlossと、post-training後に公開されたモデルのArtificial Analysis Progress Index v1を並べ、post-trainingの寄与について考察する記事。

## 著者の主張

- 著者は、o1-preview付近でProgress Indexが上がる一方、held-out code上の事前学習lossはわずかしか変化しなかった点に注目している。また、Progress Index全体の上昇には事前学習の進歩も重要だと推測している。いずれも記事著者の観察・見解である。

## 裏取り・注意点

- 記事は、図のデータ元をOpenAIのブログとArtificial Analysis Progress Index v1として示し、GPT-3.5とGPT-4の傾きに軸を合わせたと説明している。Artificial Analysisの方法論では、Progress Index v1はIRTに基づき、複数ベンチマークの結果からモデル能力とタスク難度を推定する長期比較向けの尺度と説明されている。記事の図や解釈の独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・図の説明: https://sebastianraschka.com/blog/2026/openai-pretraining-loss-vs-benchmark-scores.html
Progress Index v1の方法論: https://artificialanalysis.ai/methodology/progress-index

## 変更履歴

- 2026-12-28: 初回登録
