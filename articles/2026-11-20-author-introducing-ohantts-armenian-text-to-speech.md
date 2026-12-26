---
name: "Introducing OhanTTS: Armenian Text-to-Speech"
genre: "tts-audio"
url: "https://huggingface.co/blog/Metric-AI/ohan-tts"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "記事に記載された品質・性能値と機能説明は著者側の報告です。独立した再現確認はしておらず、性能値は記事記載のハードウェア・条件に基づきます。長い入力では生成音声が約20秒まで、参照音声の品質と正確な文字起こしに結果が依存するとされています。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CarlWang0524/status/2123825214404661409"]
fetched_at: "2026-12-26T03:37:04.770602+00:00"
---

# Introducing OhanTTS: Armenian Text-to-Speech

## テーマ

- Metric-AIのOhanTTS-v0.1を紹介する、アルメニア語を中心とした音声合成（TTS）の記事。

## 著者の主張

- 著者によると、アルメニア語を含む8言語の音声合成に対応し、3〜10秒の参照音声とその文字起こしを使った声の模倣、音声のストリーミング生成、短い説明からの声の設計ができる。記事には評価値と、共有NVIDIA GB10上でのローカルHTTPベンチマークも掲載されています。これらは記事の著者による説明・報告で、独立実測ではありません。

## 裏取り・注意点

- 記事本文で確認できる対応言語はアルメニア語、英語、スペイン語、アラビア語、ロシア語、中国語（標準中国語）、日本語、フランス語です。著者は1リクエストあたりの生成音声を約20秒までとしており、長い入力は分割するよう案内しています。参照音声を使う場合は話者の許可を得るよう注意があります。記事はSGLang-OmniのOpenAI互換音声合成エンドポイントとcookbookの例に言及しますが、記事自体ではセットアップや完全な呼び出し手順を詳述していません。記事記載の内容について、実機での動作・再現性は未確認です。

対応言語: 記事はOhanTTSの音声合成対応言語としてアルメニア語、英語、スペイン語、アラビア語、ロシア語、標準中国語、日本語、フランス語を記載。（出典: https://huggingface.co/blog/Metric-AI/ohan-tts）
日本語対応: 音声合成の出力言語として日本語に対応すると記事に記載。（出典: https://huggingface.co/blog/Metric-AI/ohan-tts）

## 出典

- [Introducing OhanTTS: Armenian Text-to-Speech](https://huggingface.co/blog/Metric-AI/ohan-tts) — Metric-AI Community Article。

## 変更履歴

- 2026-12-26: 初回登録
