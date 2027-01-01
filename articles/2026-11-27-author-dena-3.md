---
name: "DeNA、相づちを聞き逃さない日本語音声認識モデル3種を無償公開"
genre: "article"
url: "https://pc.watch.impress.co.jp/docs/news/2159894.html"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "改善値はDeNAが設定した評価データ・条件での報告。合成音声を含む評価結果が実際の会話や他の環境でも同様に得られるかは、この記事からは確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/pc_watch/status/2126160859412283626"]
fetched_at: "2027-01-01T01:52:43.218985+00:00"
---

# DeNA、相づちを聞き逃さない日本語音声認識モデル3種を無償公開

## テーマ

- DeNAが音声対話向けに追加学習した日本語音声認識（ASR）モデル3種を公開した件を紹介する記事。相づちの認識と、雑音だけの音声から言葉を生成する問題への対策が主題。

## 著者の主張

- PC Watchの記事は、Nemotron版・Parakeet-ja版・Haas-ja版の重みをHugging Faceで無償公開し、追加学習により短い相づちの書き起こしや雑音への誤認識を改善したと紹介している。改善内容や数値はDeNAの報告として扱う。

## 裏取り・注意点

- DeNA Engineeringの技術記事（2026-11-26）は、評価方法・学習データ・学習上の工夫と各モデルの結果を説明している。たとえば同記事はNemotronの相づち読みCERが54.8%から17.3%に下がったと報告し、合成音声を使った評価区分も記載している。これはDeNAによる評価結果であり、独立した実機検証や一般環境での効果を示すものとは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PC Watch記事：https://pc.watch.impress.co.jp/docs/news/2159894.html
DeNA Engineering（著者による技術解説）：https://engineering.dena.com/blog/2026/11/asr-finetuning-voice-dialogue/
DeNA公式Hugging Faceモデルページ：Nemotron https://huggingface.co/dena-ai/nemotron-3.5-asr-streaming-0.6b-ja-dialogue ／ Parakeet-ja https://huggingface.co/dena-ai/parakeet-tdt_ctc-0.6b-ja-dialogue ／ Haas-ja https://huggingface.co/dena-ai/Haas-ja-v1.0-dialogue

## 変更履歴

- 2027-01-01: 初回登録
