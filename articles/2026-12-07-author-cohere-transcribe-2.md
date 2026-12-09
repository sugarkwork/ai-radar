---
name: "Cohere Transcribe 2 公式発表と音声文字起こし手順"
genre: "tts-audio"
url: "https://cohere.com/blog/transcribe-2"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "記事に記載されたベンチマークや性能・機能の主張はCohereによる報告で、独立に検証していない。API例およびローカル実行手順の実用性・再現性も未確認。OpenRouterの秒単価は記事公開時の記載であり、現在の料金とは限らない。"
type: "article"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/KOF97AI/status/2130453358540673158"]
fetched_at: "2026-12-09T03:57:13.373911+00:00"
---

# Cohere Transcribe 2 公式発表と音声文字起こし手順

## テーマ

- Cohereが音声認識モデル Transcribe 2（2B）と Transcribe 2 Nano（450M）を発表した記事。記事はApache 2.0のオープンウェイト、14言語、単語単位タイムスタンプ、自動言語検出、verbatim/clean転写モードを紹介する。

## 著者の主張

- Cohereは、Transcribe 2が同社の評価したオープンウェイトモデルの中で英語・多言語ベンチマークのWERが最も低く、Nanoは従来モデルの4分の1のサイズだと主張する。記事のスナップショットでは両モデルのパラメータ数、対応言語、機能、Apache 2.0ライセンスを示す。これらの性能評価は記事著者の報告である。記事掲載時のOpenRouter料金として、音声1秒あたりTranscribe 2が$0.000025、Nanoが$0.00000833と記載。

## 裏取り・注意点

- 公式ブログはAPIによる転写例として、`https://api.cohere.com/v2/audio/transcriptions` に `model=cohere-transcribe-2.0`、`language=auto`、`response_format=verbose_json`、`timestamp_granularities[]=word`、音声ファイルを指定するcurl手順を掲載。認証には `CO_API_KEY` が必要。ローカル利用についてはHugging Faceの重みとTransformers quickstartを案内するが、記事内にはローカル実行コマンド一式はない。別途開いた公式ドキュメントでは14言語に日本語を含むこと、2モデルのパラメータ数、API仕様、対応ファイル形式と最大25MBを確認した。APIには無料・レート制限付き試用キーの案内がある。手順の実行、性能、料金条件の独立検証はしていない。

対応言語: 英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（普通話）、日本語、韓国語、ベトナム語、アラビア語。Transcribe 2 / Nanoの音声認識入力言語として公式記事が列挙。（出典: https://cohere.com/blog/transcribe-2）
日本語対応: 日本語音声の文字起こしに対応すると公式記事が明記。Transcribe 2およびNanoに共通する対応言語一覧に含まれる。（出典: https://cohere.com/blog/transcribe-2）

## 出典

- [Cohere公式ブログ（2026-12-07）](https://cohere.com/blog/transcribe-2) — モデル概要、性能に関する著者の主張、API例、重み配布先と記事掲載時のOpenRouter価格。\n[Cohere公式Transcribeドキュメント](https://docs.cohere.com/docs/transcribe) — 対応言語、モデル仕様、APIのファイル形式・容量上限。

## 変更履歴

- 2026-12-09: 初回登録
