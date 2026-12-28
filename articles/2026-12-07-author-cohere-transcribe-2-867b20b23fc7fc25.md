---
name: "Cohere Transcribe 2の公開と音声認識ベンチマークを紹介する記事"
genre: "article"
url: "https://ai.freelance-job.com/article/6b1736cd01fd2761cd8b9bdd"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "Whisper large-v3との差について、記事は3.45ポイントとする一方、Cohere公式記事の比較表ではTranscribe 2が4.39%、Whisper large-v3が4.50%（差0.11ポイント）。公式記事の別の説明には3.45ポイント差との記述もあり、比較元または算出条件を確認できない。記事中の「商用利用まで無制限」という表現もApache 2.0の条件を超える断定として扱わず、ライセンス本文の確認が必要。ベンチマーク値はCohere公表値で、独立実測ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aip_pr/status/2130444847031185612"]
fetched_at: "2026-12-28T21:58:10.613563+00:00"
---

# Cohere Transcribe 2の公開と音声認識ベンチマークを紹介する記事

## テーマ

- Cohereの音声認識モデルTranscribe 2およびTranscribe 2 Nanoの公開と、Cohereが示す性能・機能を紹介する記事。

## 著者の主張

- 記事は、Transcribe 2の英語7データセット平均WERを4.39%とし、Whisper large-v3より3.45ポイント低いと説明する。またApache 2.0で公開され、商用利用も可能と述べる。これらは記事およびCohereの発表内容であり、独立した再測定結果ではない。

## 裏取り・注意点

- Cohere公式資料はTranscribe 2を2Bパラメータの音声認識モデルとして説明し、単語単位のタイムスタンプ、自動言語検出、verbatim/clean出力、14言語への対応を記載している。日本語は対応言語に含まれる。公式ブログの英語比較表ではTranscribe 2が4.39%、Whisper large-v3が4.50%で、記事の3.45ポイント差と一致しない。比較元または算出条件は確認できないため、差の断定には注意。モデルの機能・制限や実行条件は公式モデルカードに記載があるが、この記事自体は性能を独立検証したものではない。

対応言語: 音声認識の入力言語として14言語（英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語〈普通話〉、日本語、韓国語、ベトナム語、アラビア語）。（出典: https://cohere.com/blog/transcribe-2）
日本語対応: 日本語音声の文字起こしに対応するとCohere公式発表が明記。音声認識の入力言語としての対応。（出典: https://cohere.com/blog/transcribe-2）

## 出典

- 記事本文: https://ai.freelance-job.com/article/6b1736cd01fd2761cd8b9bdd
Cohere公式発表: https://cohere.com/blog/transcribe-2
CohereLabs公式モデルカード: https://huggingface.co/CohereLabs/cohere-transcribe-2.0

## 変更履歴

- 2026-12-28: 初回登録
