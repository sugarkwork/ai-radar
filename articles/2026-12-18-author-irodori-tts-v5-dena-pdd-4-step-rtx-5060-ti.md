---
name: "Irodori-TTS v5のDeNA PDD 4-step版をRTX 5060 Tiで試した記録と蒸留手法の解説"
genre: "article"
url: "https://make-profit.net/2026/12/18/genai-lab-223-irodori-tts-v5-small-pdd-4step-dena-dec-11-japanese-tts-on-rtx-5060-ti-16gb-9-8s-audio-in-0-72s-gpu-6-2gb-cer-0-73-vs-0-76-transcription-exact-match-kokoro-missed-ssd-ai-voice-caption-or/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified：RTX 5060 Tiでの速度・GPUメモリ使用量・文字起こし結果は記事著者の実測報告で、独立確認していない。記事の蒸留手法の説明は技術情報として参照できるが、記事だけでは同じ実用結果の再現性を確認できない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133691328857038905"]
fetched_at: "2026-12-24T23:28:09.470873+00:00"
---

# Irodori-TTS v5のDeNA PDD 4-step版をRTX 5060 Tiで試した記録と蒸留手法の解説

## テーマ

- DeNAのIrodori-TTS v5-Small PDD 4-step版について、著者がRTX 5060 Ti 16GB搭載のWindows環境で試した記録と、配布元が説明するモデルの評価・蒸留方法を紹介する記事。

## 著者の主張

- 著者は、9.8秒の日本語音声を2回目の生成で0.72秒、GPU最大6.22GBで生成したと報告し、利用した音声認識で入力文と一字一句一致したと述べている。これらは著者の環境・試行での報告であり、独立実測ではない。

## 裏取り・注意点

- DeNAのモデルカードでは、PDD 4-step版を日本語の13,536文で各5回評価し、40-step版とのCER、話者類似度、UTMOSなどを掲載している。また、4-step版の使用例として、指定リビジョンの実行環境への差し替え、チェックポイントの読み込み、参照音声またはvoice captionを使った合成手順を示している。DeNAの技術記事は、128区間を4ブロックに分けて推論する蒸留の仕組みと評価条件を説明している。記事著者の速度・メモリ・文字起こし結果は配布元の評価とは別の報告であり、同じ条件での再現性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事、DeNAのIrodori-TTS-v5-Small-PDD-4stepモデルカード、DeNA Engineeringの蒸留手法解説。

## 変更履歴

- 2026-12-24: 初回登録
