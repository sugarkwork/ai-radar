---
name: "Unsloth says it can train Qwen4 adapters on roughly 1-bit GGUF files"
genre: "article"
url: "https://maccus.fr/en/unsloth-gguf-training/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "速度・メモリ・精度の数値はUnsloth自身のテストとして報告されたもので、独立実測ではない。記事が挙げる制約として、llama.cppの最低対応版、異なる量子化版間でのアダプター互換性、Ollama/LM Studioでの読み込み可否は不明。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130528629587140798"]
fetched_at: "2026-12-28T20:02:31.377991+00:00"
---

# Unsloth says it can train Qwen4 adapters on roughly 1-bit GGUF files

## テーマ

- Unslothのv0.1.930-betaで追加・更新されたGGUF上のLoRA学習と、Qwen4アダプターのllama.cppでの利用を解説する記事。

## 著者の主張

- 記事によると、UnslothはQwen4のGGUFを使ったLoRA学習に対応し、量子化度のおよそ1-bitからBF16まで動作すると説明している。記事はさらにGGUF int8 base設定、各種GPU・Macでの速度改善、精度やメモリ使用量に関するUnslothの数値を紹介する。これらの性能値はUnsloth側の測定として扱う。

## 裏取り・注意点

- Unsloth公式v0.1.930-betaリリースノートには、GGUF学習、Qwen4 LoRAのllama.cppでの読み込み、GGUF int8 base設定とその測定条件が記載されている。記事にある操作例は、ダウンロード済みGGUFをTrainページで選び、学習後に生成されたGGUFアダプターをチャット設定で付けるというもの。ただし、記事が参照する公式リリースノートは個々の環境での再現や独立した性能評価を示すものではない。llama.cppの最低対応版や量子化版をまたぐ互換性などは記事でも未確定とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と掲載日：[MACCUS記事](https://maccus.fr/en/unsloth-gguf-training/)。機能およびUnsloth自身の測定値：[Unsloth v0.1.930-beta公式リリースノート](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta)。

## 変更履歴

- 2026-12-28: 初回登録
