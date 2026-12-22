---
name: "Running usable 30B and working 120B models on iOS—plus Kokoro TTS and Whisper STT over a local OpenAI-compatible API"
genre: "article"
url: "https://reddit.com/r/LocalLLaMA/comments/1xxoabt/running_usable_30b_and_working_120b_models_on"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "ベンチマーク値、iOSのメモリ上限、プライバシー、API互換性などは投稿者またはリンク先の説明で、独立検証は確認できていない。投稿時点ではApp Store審査中と記載されているため、提供状況も投稿時点の情報。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122632599331836222"]
fetched_at: "2026-12-22T21:17:23.176592+00:00"
---

# Running usable 30B and working 120B models on iOS—plus Kokoro TTS and Whisper STT over a local OpenAI-compatible API

## テーマ

- Inpherio LiveをiPhone/iPad上のローカルAIサーバーとして紹介し、MoEモデルの重みをフラッシュストレージから読み出す方式、OpenAI互換API、Whisper STT、Kokoro TTSを説明する投稿。

## 著者の主張

- 投稿者は、改変したllama.cppでMoE重みをストレージから逐次読み込み、利用中のexpertをRAMに保持すると説明。投稿内では、gpt-oss 120BをM1 iPad Proで4.5 tokens/s、Qwen3 30BをiPhone 17 Pro Maxで10.9 tokens/s、同iPadで16.5 tokens/sと報告している。OpenAI互換の各APIパスとOllama API、画像入力、Whisper、Kokoroにも対応すると述べる。これらは投稿者の説明・報告である。

## 裏取り・注意点

- 投稿にリンクされたInpherio公式ページにも、ストレージ読み込みによる大規模モデル実行と性能値、API利用手順が掲載されている。ただし、公式ページの説明も提供者自身の記述で、独立した実測の証明ではない。投稿時点ではApp Store審査中とされており、投稿のベンチマーク値や「ゼロクラウド」等の主張を独立検証した資料は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://reddit.com/r/LocalLLaMA/comments/1xxoabt/running_usable_30b_and_working_120b_models_on

投稿者が示す公式ページ: https://inpherio.co.uk/iphone

## 変更履歴

- 2026-12-22: 初回登録
