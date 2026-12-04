---
name: "Quantifying and Bridging the Spoken–Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis"
genre: "tts-audio"
url: "https://arxiv.org/abs/2611.37197"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "HTR Datasetの一般公開状況は、確認した論文ページでは確認できていません。精度改善値は論文内の特定モデル・ベンチマークでの報告です。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/arXivExpress/status/2127562348986823132"]
fetched_at: "2026-12-01T09:38:07.490863+00:00"
---

# Quantifying and Bridging the Spoken–Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis

## テーマ

- 日本語TTSでは、書き言葉に多く現れる漢字語がポッドキャスト音声では稀なため、読みの学習データが不足しうるという語彙ギャップを分析。論文は、難読語の読みをルビで指定した教師モデルで合成音声を作り、通常のテキスト入力で動くTTSの学習に利用する方法を検討しています。

## 著者の主張

- 著者らは、ポッドキャスト音声と書き言葉の語彙を比較し、書き言葉には同規模の音声より多くの漢字語が含まれると報告しています。HardToRead（HTR）Datasetは、検証済み約5,930万発話・約13.9万時間、約12.6万の語と読みの組から構成。Qwen3-TTS-12Hz-1.7B-Baseのポッドキャスト追加学習にHTRを加えた実験では、SpeechFreq-Yomiの対象文の読み精度が52.9%から92.3%に上がったとしています。これらは論文中の実験結果です。

## 裏取り・注意点

- arXiv掲載の論文本文で、手法、データ規模、評価セットと実験条件を確認しました。実験は特定の日本語TTSモデルとベンチマークに基づくため、別モデルや実利用で同じ改善が得られるとは限りません。HTR Datasetの一般公開状況は確認できていません。

対応言語: 日本語。論文が扱うのは日本語テキストのTTS読み上げと、漢字語の読みの学習・評価。（出典: https://arxiv.org/html/2611.37197v1）
日本語対応: 対応対象として明記。日本語の書き言葉に含まれる漢字語の読み上げを扱い、論文内の評価と学習実験も日本語TTSを対象とする。報告された改善は実験したモデル・データ・評価条件に依存する。（出典: https://arxiv.org/html/2611.37197v1）

## 出典

- arXiv論文ページ（公開日・概要）: https://arxiv.org/abs/2611.37197
論文本文: https://arxiv.org/html/2611.37197v1

## 変更履歴

- 2026-12-04: 初回登録
