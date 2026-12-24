---
name: "ZONOS3-Smallの機能・評価・推論要件をまとめた解説"
genre: "tts-audio"
url: "https://neuralbrew.ai/en/articles/2026/12/zyphra-zonos3-small-open-source-audio-61b-moe-apache-2/"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "記事はbf16推論にH100を3基必要と記載する一方、公式READMEはbf16モードにH100を2基と記載しており、必要台数の範囲に差がある。利用構成の詳細は記事とREADMEだけでは確定できない。記事中の性能値はZyphra自身の評価を含み、独立した再現確認ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135933636927164536"]
fetched_at: "2026-12-24T05:04:00.200719+00:00"
---

# ZONOS3-Smallの機能・評価・推論要件をまとめた解説

## テーマ

- Zyphraの音声モデルZONOS3-Smallについて、TTS、音声認識（ASR）、音声翻訳、音声理解、モデル構成、推論要件、評価結果をまとめた技術解説。

## 著者の主張

- 記事は、システムプロンプトやインラインタグで音声の話し方を指定でき、ASRの出力形式もプロンプトで制御できると説明する。また、100以上の音声言語と195の翻訳言語、8ビット量子化時のモデル重み58 GB、各種ベンチマーク結果を紹介している。これらの機能・数値のうち性能評価はZyphra自身の評価を含む。

## 裏取り・注意点

- Zyphra公式資料は、TTS、ASR、音声理解、プロンプトとタグによる制御、および日本語を含む音声言語を記載している。公式GitHub READMEにも対応機能と推論要件の記載がある。記事とREADMEではbf16推論のH100台数が異なるため、構成条件は要確認。実機での再現性や実用上の性能は独立確認されていない。

対応言語: 公式モデルカードはTTS・ASRの主要音声言語を100以上、音声翻訳の対象言語を195と記載。言語やタスクによって範囲が異なる。（出典: https://huggingface.co/Zyphra/ZONOS3-Small）
日本語対応: 公式モデルカードの主要音声言語一覧に日本語を記載。TTS・ASRの記載範囲で対応言語として示されている。翻訳の入力・出力で日本語がどの条件で使えるかは、この一覧だけでは個別に確認できない。（出典: https://huggingface.co/Zyphra/ZONOS3-Small）

## 出典

- 記事の公開日・記載内容: Neural Brew記事。モデル機能・プロンプト制御・構成: Zyphra公式モデル解説。対応言語・ライセンス・推論要件: Hugging FaceモデルカードおよびZyphra公式GitHub README。

## 変更履歴

- 2026-12-24: 初回登録
