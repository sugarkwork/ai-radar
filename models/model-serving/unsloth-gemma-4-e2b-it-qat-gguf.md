---
name: "Unsloth Gemma 4 E2B IT QAT GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/gemma-4-E2B-it-qat-GGUF"
model: "unsloth/gemma-4-E2B-it-qat-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にあるネットブック上での稼働は、このモデルカードからは確認できず、必要メモリや実行性能も明示されていない。実用・再現性は未確認。"
downloads: 71775
likes: 122
created: "2026-06-05"
updated: "2026-07-17"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121501896699473995"]
fetched_at: "2026-12-15T06:57:40.066489+00:00"
---

# Unsloth Gemma 4 E2B IT QAT GGUF

## 出来ること

- Gemma 4 E2B instruction-tunedモデルのQAT GGUFを配布。モデルカードはGemma 4をテキスト・画像入力（E2Bでは音声入力も対応）とテキスト出力に対応するマルチモーダルモデルと説明している。これは配布者による説明であり、この候補の実機動作や個別性能の独立測定ではない。

## 目的・背景

- モデルカードによると、QAT版はbfloat16に近い品質を保ちつつ、モデル読み込みに必要なメモリを大幅に削減することを目的としている。品質・削減効果はカード上の説明で、ここでは独立検証していない。

## 収録ファイル

- リポジトリにはUD-Q2_K_XL、UD-Q4_K_XLのGGUF重み、複数形式のmmproj GGUF、MTP drafter GGUFなどが掲載されている。ファイルの実ダウンロードや破損検査はしていない。

## 実行条件

- モデルカードはllama.cppについてmacOS/Linux、Windows (WinGet)、ソースビルド、Dockerの手順を示す。必要なRAM/VRAM、推奨ハードウェア、ネットブックでの実用性はカード内で確認できない。利用には該当ランタイムとモデルファイルが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例：Windowsでは `winget install llama.cpp` の後、`llama cli -hf unsloth/gemma-4-E2B-it-qat-GGUF:UD-Q4_K_XL` で端末から推論する。サーバーを起動する場合は同じモデルIDで `llama serve -hf unsloth/gemma-4-E2B-it-qat-GGUF:UD-Q4_K_XL` を実行する。これは配布者の手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
