---
name: "OpenAI Releases Whisper: Open-Source Multilingual Speech Recognition Trained on 680,000 Hours"
genre: "article"
url: "https://www.alphatrad.net/blog/openai-releases-whisper-open-source-multilingual-speech-recognition-2022.html"
published: "2022-09-27"
flags: ["unverified"]
risk_notes: "記事が述べる字幕初稿への利用や作業時間短縮について、独立した効果測定は記事内にない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Alphatrad_WW/status/2130135404795789744"]
fetched_at: "2027-01-02T07:23:13.031853+00:00"
---

# OpenAI Releases Whisper: Open-Source Multilingual Speech Recognition Trained on 680,000 Hours

## テーマ

- Whisperの多言語音声認識、非英語音声から英語への音声翻訳、および文字起こし・字幕作成での確認事項を紹介するAlphatradの解説記事。

## 著者の主張

- 記事はWhisperを文字起こしや字幕の初稿に活用できるとし、固有名詞・数値・音声上の手掛かり・タイミングの確認を勧めている。字幕作業時間を短縮できる可能性にも触れているが、記事内に効果測定や再現可能な評価手順は示されていない。

## 裏取り・注意点

- OpenAI公式READMEは多言語音声認識、音声から英語への翻訳、言語識別を説明し、日本語音声の文字起こし例と英語翻訳例を掲載している。公式モデルカードは学習データを680,000時間とし、非英語データが98言語に及ぶと記載する。言語ごとに性能が異なり、音声で話されていない文を出力する場合があるとも説明している。現在のREADMEには後年追加されたモデルや導入条件も含まれるため、記事公開時点の仕様と同一とは限らない。

対応言語: Whisperの多言語音声認識と音声から英語への翻訳。公式READMEに日本語音声の文字起こし例があり、翻訳タスクには多言語モデルを使う。公式モデルカードは非英語の学習データが98言語と記載するが、これは全言語で同等の性能を保証する記述ではない。（出典: https://github.com/openai/whisper）
日本語対応: 日本語音声の文字起こしに対応する例が公式READMEにある。日本語音声から英語への翻訳例もあり、READMEはturboでは翻訳タスクを行えずmediumまたはlargeを使うよう案内している。（出典: https://github.com/openai/whisper）

## 出典

- 対象記事: https://www.alphatrad.net/blog/openai-releases-whisper-open-source-multilingual-speech-recognition-2022.html
OpenAI公式README: https://github.com/openai/whisper
OpenAI公式モデルカード: https://github.com/openai/whisper/blob/main/model-card.md

## 変更履歴

- 2027-01-02: 初回登録
