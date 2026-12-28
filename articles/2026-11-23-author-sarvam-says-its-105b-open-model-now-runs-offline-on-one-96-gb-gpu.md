---
name: "Sarvam says its 105B open model now runs offline on one 96 GB GPU"
genre: "article"
url: "https://maccus.fr/en/sarvam-105b-single-gpu/"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "速度・ベンチマーク値はSarvam自身の測定として記事に記載されている。記事公開時点ではvLLMの修正が未統合とされるが、Sarvamの後日の公式発表ではvLLM 0.33.0での対応を説明しているため、記事中の統合状況は公開時点の情報として扱う。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125443145026412741"]
fetched_at: "2026-12-28T13:16:13.131218+00:00"
---

# Sarvam says its 105B open model now runs offline on one 96 GB GPU

## テーマ

- Sarvam-105B-1711の65 GB NVFP4版をRTX PRO 6000 Blackwell（96 GB）で動かす構成と、長い入力を扱う際のKV cache設定、vLLMの小容量メモリ制約への修正を解説する記事。

## 著者の主張

- 記事は、SarvamがNVFP4版の単一GPU実行とオフライン利用を示し、8-bit KV cacheによって長文入力時に保持できるテキスト量や初回応答までの時間を改善したと報告している、と説明する。速度・ベンチマーク値はSarvamの測定として扱われている。

## 裏取り・注意点

- Sarvamの公式発表は65 GBのNVFP4版、単一ワークステーションGPUでの実行、vLLMを使った提供構成を説明している。記事はキャッシュ設定とvLLM修正の技術的背景を解説する知識記事であり、記事記載の数値を独立実測とみなす根拠はない。記事公開時点のvLLM修正状況と、その後の公式発表にあるvLLM 0.33.0での対応は時点を分けて読む必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日：[MACCUS](https://maccus.fr/en/sarvam-105b-single-gpu/)。モデルのリリースと提供構成：[Sarvam AI公式発表](https://www.sarvam.ai/blogs/sarvam-105b-1711)。NVFP4モデルカード：[Hugging Face](https://huggingface.co/sarvamai/sarvam-105b-1711)。

## 変更履歴

- 2026-12-28: 初回登録
