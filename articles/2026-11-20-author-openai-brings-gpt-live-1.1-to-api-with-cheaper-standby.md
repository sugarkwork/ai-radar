---
name: "OpenAI Brings GPT-Live-1.1 to API With Cheaper Standby"
genre: "article"
url: "https://thedefiant.io/frontier/ai/openai-brings-gpt-live-1-1-to-api-with-cheaper-standby"
published: "2026-11-20"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2124087847515013582"]
fetched_at: "2026-12-26T12:23:25.624990+00:00"
---

# OpenAI Brings GPT-Live-1.1 to API With Cheaper Standby

## テーマ

- OpenAIの音声モデルGPT-Live-1.1のAPI提供と、WebRTCセッションで利用できるstandby課金設定。

## 著者の主張

- 記事によると、音声モデルの料金はactive時に毎分0.05ドル、standby時に毎分0.02ドルで秒単位課金。standbyはWebRTCセッションで設定が必要で、任意の5〜60秒のタイムアウトを設定すると、入出力の文字起こしがない状態が続いた後にstandbyへ戻る。standby中も接続は維持され、発話があると処理を再開する。OpenAIは新モデルについて、多言語会話での発音、アクセントの一貫性、文字起こしの改善を説明している。

## 裏取り・注意点

- 記事は料金と設定方法の根拠としてOpenAIの料金表、Live API文書、設定ガイド、コストガイドにリンクしている。記事の説明では、タイムアウト前の無音や処理中のバックエンド待ち時間はactive課金に含まれ、マイクをミュートしただけではstandbyにならない。standbyから復帰した直後は短い発話への応答が遅くなる場合がある。バックエンドモデルやツールの利用料は別料金。モデルの改善点はOpenAIの説明として紹介されており、記事内で独立した性能測定を示しているわけではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- The Defiant, “OpenAI Brings GPT-Live-1.1 to API With Cheaper Standby” — https://thedefiant.io/frontier/ai/openai-brings-gpt-live-1-1-to-api-with-cheaper-standby

## 変更履歴

- 2026-12-26: 初回登録
