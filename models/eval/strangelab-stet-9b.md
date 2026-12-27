---
name: "Stet-9B"
genre: "eval"
url: "https://huggingface.co/strangelab/stet-9b"
model: "strangelab/stet-9b"
license: "apache-2.0"
downloads: 363
likes: 0
created: "2026-12-09"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "ベンチマーク数値はモデル作者の報告で、独立実測ではない。公式カードも誤りが残ると明記している。日本語は英語専用の対象範囲外。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131662085734175060"]
fetched_at: "2026-12-27T11:22:16Z"
---

# Stet-9B

## 出来ること

- 英語文章の推敲・書き換えを行い、数値、事実、帰属、条件、例外などの保持を目指すモデル。監査用LoRAを使って編集文を元文と照合し、必要に応じて修正する2段階の手順が案内されている。

## 目的・背景

- 文章を読みやすく整える際に、重要な数値や留保条件が変化・脱落する問題への対策として公開された。公式カードの作者評価では、未見の英語文章80件の書き換えで重大な誤りが6件、基盤のQwen3.5-9B単体では47件と報告されている。重大な誤りはゼロではなく、これは作者のベンチマーク結果。

## 収録ファイル

- BF16形式のモデル重みと、40.1Mパラメータの監査用LoRA（auditor/）を収録。Transformers・PEFTの利用例が掲載され、GGUF版は別リポジトリとして案内されている。

## 実行条件

- 公式の2段階実行例はPython、PyTorch、Transformers、PEFT、safetensors、Accelerate、SentencePieceを使い、BF16重みをdevice_map="auto"で読み込む。具体的な必要VRAMやGPU要件は確認できない。

対応言語: 公式モデルカードの対象範囲は英語の文章推敲・書き換え（tighten、clarify、restructure）と、根拠のあるメモから文章への変換。（出典: https://huggingface.co/strangelab/stet-9b）
日本語対応: 日本語は公式に示された対象範囲外。カードは英語専用と明記しており、日本語対応を裏付ける記載はない。（出典: https://huggingface.co/strangelab/stet-9b）

## 使い方

- 1回目は監査アダプターを無効にして編集し、2回目は監査用LoRAを適用して元文と編集文を照合する。公式カードにTransformersとPEFTを使うPython例、およびvLLMでLoRAを使う例がある。作者はPASS判定後も出力を元文と確認するよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
