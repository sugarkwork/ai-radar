---
name: "話の途中で割り込める。日本語AI「LLM-jp-Moshi-v1.1」は相づちも打つ"
genre: "article"
url: "https://pc.watch.impress.co.jp/docs/news/2167881.html"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "記事記載の実行条件（Python 3.10以降、Linux GPU環境、topic-promptedはVRAM 24GB以上・macOS非対応）はこの記事で確認した。公式発表ページにはこれらの詳細な実行条件の記載がないため、公式実装のREADMEや環境別の要件との照合は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137195420308942898"]
fetched_at: "2026-12-28T04:09:23.134022+00:00"
---

# 話の途中で割り込める。日本語AI「LLM-jp-Moshi-v1.1」は相づちも打つ

## テーマ

- PC WatchによるLLM-jp-Moshi-v1.1の紹介。日本語音声の入力と出力を同時に行うモデルの構成と利用条件を解説している。

## 著者の主張

- 記事によると、baseとtopic-promptedの2モデルがHugging FaceでApache License 2.0のもと配布される。topic-promptedはテキストで15種類の話題から指定して会話を始められる。実行にはPython 3.10以降とLinuxのGPU環境が必要で、topic-promptedには24GB以上のVRAMと専用推論サーバーが必要、macOSには対応しないと説明。両モデルは試作段階で、不自然な応答や誤情報、不適切な出力があり得るとしている。これらの実行条件と不具合傾向は記事の記述であり、独立した実機検証としては扱わない。

## 裏取り・注意点

- 国立情報学研究所の公開発表は、2モデルの公開、Apache License 2.0、日本語の同時双方向音声対話、15話題を指定できるtopic-prompted、約4,000時間の日本語合成対話音声を用いた学習を確認している。研究所はv1.1で従来モデルより話題追従性が向上したと説明している。PC Watch記事の個別環境要件は公式発表ページでは確認できず、別の公式実装資料との照合も未確認。実用性や再現性はこの記事・公式発表の記載だけから独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PC Watch記事（公開日 2026-12-25）：https://pc.watch.impress.co.jp/docs/news/2167881.html
国立情報学研究所 大規模言語モデル研究開発センターの公開発表（2026-12-22）：https://llmc.nii.ac.jp/topics/20261222/

## 変更履歴

- 2026-12-28: 初回登録
