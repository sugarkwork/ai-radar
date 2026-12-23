---
name: "OpenAI’s Jalapeño chip posts its first agentic benchmark"
genre: "article"
url: "https://news.sulat.com/2026/12/16/openai-jalapeno-agentx/"
published: "2026-12-16"
author: "JP Caparas"
flags: ["unverified"]
risk_notes: "Jalapeñoの性能値はOpenAI提出のOfficial Preview。著者が確認したのは公開トレースの集計であり、チップの性能を独立測定したものではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/0xGky/status/2133951924391096636"]
fetched_at: "2026-12-23T09:49:26.357277+00:00"
---

# OpenAI’s Jalapeño chip posts its first agentic benchmark

## テーマ

- OpenAI JalapeñoとNVIDIA Vera Rubin NVL72のAgentX推論性能比較。長い会話履歴、サブエージェント、KVキャッシュを含む負荷で、電力容量当たりの総トークン処理量と遅延の関係を扱う。

## 著者の主張

- 著者はMuse Spark 1.3/Open 816B、FP4で、Jalapeñoが22.1百万 tokens/s/MW、P90遅延4.36秒、Vera Rubinが1.29百万 tokens/s/MW、4.39秒と報告。約17倍は低遅延側の比較点。著者はUbuntu 24、4コア、16GB環境で公開トレースを集計し、393セッション、98,827リクエスト、入力中央値142,016、出力中央値444トークンを得たと述べる。記事にはagentx-harness==1.0.14の導入コマンドとtraces.jsonlを集計するPython例がある。

## 裏取り・注意点

- SemiAnalysisの2026年12月14日付結果ページでFP4、処理量、P90遅延を確認。MWはシステム全体の供給電力容量を基準とする。AgentXは複数ターンの履歴や共有プレフィックスを再現するため、総トークン数は新規生成トークン数と同一ではない。比較倍率は他の遅延点、モデル、負荷に一般化できない。著者の集計実施は本人の報告。記事にはOpenAI等のアンバサダーであるとの開示がある。利用時は公式のAgentX方法論と各測定点の条件を参照。実用・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 掲載記事 https://news.sulat.com/2026/12/16/openai-jalapeno-agentx/
測定結果 https://inferencex.semianalysis.com/news/2026-12-14-agentx-jalapeno-muse-spark
方法論 https://inferencex.semianalysis.com/about
AgentX測定点一覧 https://inferencex.semianalysis.com/infx/inference/agentic

## 変更履歴

- 2026-12-23: 初回登録
