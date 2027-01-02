---
name: "Qwen4-35B-A3B-GSQ-RCO-Uncensored-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/Abiray/Qwen4-35B-A3B-GSQ-RCO-Uncensored-abliterated-GGUF"
model: "Abiray/Qwen4-35B-A3B-GSQ-RCO-Uncensored-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "利用者向けの対応言語はモデルカードで明記を確認できず不明。配布者が示すWikiText-2のPPL/KLD測定条件と拒否挙動のテスト結果は独立実測ではない。"
downloads: 718067
likes: 82
created: "2026-12-06"
updated: "2026-12-16"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2130278667029000391"]
fetched_at: "2027-01-01T23:45:40Z"
---

# Qwen4-35B-A3B-GSQ-RCO-Uncensored-abliterated-GGUF

## 出来ること

- Qwen4-35B-A3Bを元にしたGGUF量子化モデル。配布者は、GSQ-RCO量子化とQSAで調整したrank-2 abliteration deltaを組み合わせた重み変更版と説明している。標準のllama.cpp、KoboldCpp、LM Studio、PolyStrata、Ollamaで利用できると記載されている。画像入力には別途vision projectorが必要。

## 目的・背景

- 配布者の説明では、複数の量子化サイズを提供しつつ、元モデルより拒否を減らすことを目的とする。拒否がなくなる保証はないと明記されている。

## 収録ファイル

- 複数のK/IQ量子化GGUF、Engram用Shard 2、任意の画像入力用BF16 vision projectorを配布。Shard 1は量子化により約13.81〜21.06 GB、Engram shardはQ8_0で約21.76 GB、IQ4_NLで約11.52 GB、vision projectorは約903 MBとモデルカードに記載。

## 実行条件

- llama.cpp等の対応ランタイムが必要。モデルカードの例ではShard 1とEngram shardを揃え、Engram shardをShard 1と同じ接頭辞の`00002-of-00002`名にリンクまたはリネームする。画像入力には`mmproj`を指定し、最近のupstream llama.cppでは`llama-mtmd-cli`または`llama-server`を使うよう案内されている。配布者の目安では量子化によりGPU側の必要量は約11.92〜18.67 GiBで、実際のVRAM使用量はコンテキスト長やKV cache精度でも変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのllama.cpp例では、Hugging Face CLIで選んだ量子化のShard 1、`ngram-Q8_0.gguf`、必要なら`mmproj`を取得し、Engram shardを`00002-of-00002`として認識される名前にする。Thinking例は`llama-cli`に`--jinja`、`--temp 1.0`、`--top-p 0.95`、`--top-k 20`等を指定し、Non-Thinking例は`--temp 0.7`、`--top-p 0.80`、`--presence-penalty 1.5`、`--reasoning-budget 0`等を指定する。モデルカードにはコマンド例とファイル名の詳細がある。

## 変更履歴

- 2027-01-02: 初回登録
