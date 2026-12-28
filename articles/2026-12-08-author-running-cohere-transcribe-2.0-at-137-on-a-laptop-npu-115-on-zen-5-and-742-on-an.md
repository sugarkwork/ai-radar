---
name: "Running Cohere Transcribe 2.0 at 137× on a Laptop NPU, 115× on Zen 5, and 742× on an RTX 5090 (With Zero Word Loss)"
genre: "article"
url: "https://huggingface.co/blog/Abdelkareem/running-cohere-transcribe-20-at-137-on-a-laptop-np"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "処理速度、トークン一致、精度に関する数値は著者が記事内で報告した結果で、独立検証は未確認。記事の手順・技術説明と著者のベンチマーク主張を区別して参照すること。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130605135139065974"]
fetched_at: "2026-12-28T16:22:54.981323+00:00"
---

# Running Cohere Transcribe 2.0 at 137× on a Laptop NPU, 115× on Zen 5, and 742× on an RTX 5090 (With Zero Word Loss)

## テーマ

- Cohere Transcribe 2.0 Nanoの音声処理構成、各処理段階の最適化、および既知の文字起こしから単語単位のタイムスタンプを得る方法。

## 著者の主張

- 著者は、10.02秒の音声をLog-Mel frontend、畳み込みサブサンプリング、24層Conformer encoder、cross-attention K/V projection、自己回帰decoderの順に処理すると説明している。また、Layer 8のaux_ctc headを使い、既知の文字起こしに対して後続encoder層とdecoderを省略し、CTC log-softmaxとViterbi decodingで単語タイムスタンプを得られると記載。CPU・NPU・GPUでの速度やトークン一致率も報告している。

## 裏取り・注意点

- 記事本文には処理段階の図解、最適化の説明、実行条件を含むベンチマーク表がある。記事内の速度・一致率は著者の報告であり独立実測ではない。記事にリンクされたモデル配布ページにはtranscribe.cpp向けGGUFの構成、Quick Start、Hex 3.7.0での型制限に関する記述があるが、それらは配布ページの説明として扱い、記事自体の手順や独立した動作確認とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日、処理段階、Layer 8のaux_ctcとタイムスタンプ手順、著者報告のベンチマーク）：https://huggingface.co/blog/Abdelkareem/running-cohere-transcribe-20-at-137-on-a-laptop-np
著者がリンクするGGUF配布ページ（モデル構成、Quick Start、Hex 3.7.0についての説明）：https://huggingface.co/Abdelkareem/cohere-transcribe-2.0-nano-gguf

## 変更履歴

- 2026-12-28: 初回登録
