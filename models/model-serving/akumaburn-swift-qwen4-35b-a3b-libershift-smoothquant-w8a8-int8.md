---
name: "Swift-Qwen4-35B-A3B-LiberShift-SmoothQuant-W8A8-INT8"
genre: "model-serving"
url: "https://huggingface.co/akumaburn/Swift-Qwen4-35B-A3B-LiberShift-SmoothQuant-W8A8-INT8"
model: "akumaburn/Swift-Qwen4-35B-A3B-LiberShift-SmoothQuant-W8A8-INT8"
license: "apache-2.0"
downloads: 157
likes: 0
created: "2026-12-12"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "カードのベンチマークは作者による単一環境での測定で、独立実測ではない。記載された構成では64 GB SM 8.0 GPU、vLLMの特定nightly、ホストRAMまたはNVMe上の41 GB n-gram tableが関係する。SGLang、tensor parallelism、vision入力、SM 8.0以外のGPUは未テスト。モデルは拒否挙動を意図的に除去した研究用成果物で、カードは未フィルタ出力への同意のない利用者が触れる環境への配備を避けるよう記載している。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132251984543560081"]
fetched_at: "2026-12-26T22:11:42+00:00"
---

# Swift-Qwen4-35B-A3B-LiberShift-SmoothQuant-W8A8-INT8

## 出来ること

- Swift-Qwen4-35B-A3B-LiberShiftをW8A8 INT8に量子化したモデル。カード記載では重みは出力チャネルごとの対称INT8（GPTQ）、活性化はトークンごとの動的INT8。vLLMでのサービング例があり、作者は64 GBのSM 8.0 GPUでFP8 KV cacheとMTPを使った測定値を掲載している。

## 目的・背景

- カードによると、Ampere世代（SM 8.0）GPUでのサービングを目的とする研究用成果物。元のSwift-Qwen4-35B-A3B-LiberShiftから数値表現を変更した量子化版で、元モデルの拒否挙動を引き継ぐと作者は説明している。拒否挙動は意図的に除去されており、安全性研究、red-teaming、評価用途を想定すると明記されている。

## 収録ファイル

- カード記載の総サイズは75G（80.1 GB）。BF16のn-gram（PLE）テーブルが約41 GBを占め、モデル重みの一部、vision tower、MTP drafterなどはBF16のまま。tokenizer、chat template、processor、generation config、LICENSEは元モデルと同一とされる。

## 実行条件

- 作者が記載する確認環境はNVIDIA CMP 170HX 64 GB（SM 8.0、GA100）、ホストRAM 31 GB、NVMe上のn-gram table、vLLM 0.35.0rc1.dev267+g937ab3837、torch 2.14.0+cu130とSM80 patch。コマンド例は1,048,576-token context、FP8 KV cache、disk_offloadを使う。カードはSGLang、tensor parallelism、vision入力、SM 8.0以外のGPUを未テストとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード掲載の例は、指定nightly版のvLLMをインストールし、Hugging Face CLIで対象リポジトリをローカルへ取得してから、vllm serveにモデルのローカルパスを渡す手順。1M context、FP8 KV cache、MTP×3、reasoning parserなどの設定例が示されている。41 GBのn-gram tableをホストRAMに載せられない場合はdisk_offloadを指定し、SSD上のファイルを読むよう作者は説明している。

## 変更履歴

- 2026-12-26: 初回登録
