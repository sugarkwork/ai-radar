---
name: "ZONOS3-Small: Advanced TTS, ASR and Omni Model"
genre: "tts-audio"
url: "https://www.zyphra.com/our-work/zonos3-small"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "unverified。記載された機能・ベンチマーク・推論性能はZyphraの記事上の説明・報告であり、独立した再現性や実用性能は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/petercat721/status/2135687563973186016"]
fetched_at: "2026-12-23T23:34:13.558025+00:00"
---

# ZONOS3-Small: Advanced TTS, ASR and Omni Model

## テーマ

- ZONOS3-Smallで音声生成・音声認識・音声理解を扱う方法。記事は、TTSでsystem promptによる話し方の指定や[laughs]などのインラインタグ、ASRでsystem promptによる文字起こし形式の指定を紹介し、SGLangのOpenAI形式chat completions endpointで各タスクを提供する構成を説明している。

## 著者の主張

- Zyphraは、61Bパラメータ（3.9B active）のMoEモデルで、TTS、ASR、音声翻訳、音声質問応答などを扱うと説明。記事の評価報告ではZTTS2-Evalの35言語clean setでWER 4.84%、多言語Open ASR leaderboardで平均順位10.8の3位・open-weightモデル中1位としている。Big Bench Audioは単体79.4%、Qwen4-35B-A3Bとの組み合わせで99.1%。推論については8-bit expertsで重み58 GB、80 GB GPU 1基で実行可能、streaming時のfirst audio 0.28秒などを報告している。これらは著者による評価・性能の主張である。

## 裏取り・注意点

- 記事本文に具体的なプロンプト例と推論構成があるため、この記事自体を手順・機能の出典として登録。記事はZONOS3-Smallをserver modelと位置付け、ブラウザー・スマートフォン・ノートPC向けにはZONOS3-Miniを案内している。独立した実機検証は未実施。記事は35言語の評価範囲を示すが、利用者が入力・出力に使える対応言語一覧や日本語対応を明記していないため不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zyphra公式記事（公開日 2026-12-22）: https://www.zyphra.com/our-work/zonos3-small

## 変更履歴

- 2026-12-23: 初回登録
