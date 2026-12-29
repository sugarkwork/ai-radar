---
name: "OpenAI API Changelog：GPT-Live-1.2の音声・映像セッション更新"
genre: "article"
url: "https://developers.openai.com/api/docs/changelog"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/rion_natume/status/2137882408406180189"]
fetched_at: "2026-12-29T16:35:15.368273+00:00"
---

# OpenAI API Changelog：GPT-Live-1.2の音声・映像セッション更新

## テーマ

- OpenAIのAPI変更履歴に掲載された、GPT-Live-1.2のライブ映像入力、Responsesへの音声付き委譲、応答開始タイミングの設定。

## 著者の主張

- OpenAIは、session.modelにgpt-live-1.2を指定しWebRTCオファーに映像を含めると、通話を再開せずカメラ映像を共有できると説明している。Responses delegationではsession.delegation.responses.include_input_audioをtrueにすると、直近の利用者発話の音声を文字起こしとともに送る。session.speech_eagernessは開始時にlow、medium、highから選び、省略時はmediumとなる。

## 裏取り・注意点

- 公式ガイドによるとspeech_eagernessはセッション開始後に変更できず、設定を変えるには新しいセッションが必要。音声付き委譲には音声入力に対応するResponsesモデルが必要。声のニュアンスを正確に解釈できることや割り込みが実際に減ることは、この変更履歴だけでは保証されない。手順の実用性・再現性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI API Changelog（2026年12月18日の項目）: https://developers.openai.com/api/docs/changelog 。セッション設定の補足: https://developers.openai.com/api/docs/guides/live-conversations および https://developers.openai.com/api/reference/resources/live/methods/create

## 変更履歴

- 2026-12-29: 初回登録
