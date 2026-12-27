---
name: "Unsloth公式ガイド：GGUFのLoRA学習とRAM・SSDオフロード"
genre: "article"
url: "https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "8GB VRAMでのQwen4-35B-A3B UD-Q4_K_XLについて、ガイドはシステムRAM 32GB以上を条件として挙げている。記載された性能・互換性はUnslothの説明および測定結果であり、独立した再現確認はしていない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ItsmeAjayKV/status/2131412291983970447"]
fetched_at: "2026-12-27T16:36:20.034683+00:00"
---

# Unsloth公式ガイド：GGUFのLoRA学習とRAM・SSDオフロード

## テーマ

- UnslothでGGUFモデルにLoRAを学習し、VRAMに収まらないレイヤーをシステムRAMやSSDへオフロードする方法を解説する公式ガイド。PythonとUnsloth Desktopの手順、設定例、学習後の保存・実行方法を掲載。

## 著者の主張

- Unslothは、Qwen4-35B-A3BのUD-Q4_K_XLがRAM・SSDオフロードを使って8GB VRAMで動作すると説明し、32GB以上のRAMを推奨条件として記載している。`offload_layers="auto"`でGPU VRAM、RAM、SSDの順にレイヤーを配置する設定例がある。GGUFをpackedのまま保持してLoRAを学習し、必要に応じてSFTTrainerで学習、LoRAを保存してllama.cppで使う流れも示す。これらの対応・効果・測定値はガイドの著者であるUnslothによる説明・報告。

## 裏取り・注意点

- 公式ガイド本文で具体的な手順と設定を確認。Python手順ではUnslothとunsloth_zooの更新、`gguf>=0.17.0`、Transformers 5.18以降が必要と記載されている。モデル・量子化・シーケンス長・学習設定によって必要メモリは変わり、長いシーケンスや大きいバッチでは追加メモリが必要。ガイド掲載の性能値は独立実測ではなく、再現性も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Unsloth公式 GGUF training guide](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)（手順・設定・条件）。[Unsloth公式ブログ一覧](https://unsloth.ai/blog)（「Train your own GGUF」の公開日表示）。

## 変更履歴

- 2026-12-27: 初回登録
