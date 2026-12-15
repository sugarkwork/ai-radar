---
name: "Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF"
model: "huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF"
license: "apache-2.0"
downloads: 647375
likes: 174
created: "2026-05-19"
updated: "2026-11-10"
flags: ["unverified"]
risk_notes: "投稿の「完全無料・登録不要」や「FP8量化」はモデルカードでは確認できない。カードに掲載されたGGUF量化例はQ2_K、Q6_K、Q8_0、F16。拒否抑制や性能は配布者の説明であり、独立した実測ではない。配布者は安全フィルタリングが大きく低減され、不適切な出力の可能性があると注意している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:11:58Z"
---

# Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF

## 出来ること

- 配布者は、Qwen/Qwen3.6-35B-A3Bを基にabliterationで拒否応答を減らしたモデルと説明している。GGUF版があり、モデルカードにはllama.cppを使った実行例と、Q2_K、Q6_K、Q8_0、F16のファイルサイズが掲載されている。拒否抑制の程度や生成品質は独立に測定されていない。

## 目的・背景

- モデルカードによると、元モデルはQwen/Qwen3.6-35B-A3Bで、TransformerLensを使わず拒否を除去する粗い概念実証として作成された。配布者は安全フィルタリングが大きく低減されていると説明し、出力の確認や研究・実験環境での利用を勧めている。

## 収録ファイル

- GGUFモデル。モデルカードに掲載された例はQ2_K（13.2 GB）、Q6_K（29.2 GB）、Q8_0（37.8 GB）、F16（71.1 GB）。カードには他のバリアントへのリンクもある。

## 実行条件

- モデルカードは最新のggml-org/llama.cppを推奨し、LinuxでCUDAを有効にするビルド例とllama-cliの実行例を掲載している。例ではCMakeとCUDA対応ビルド環境を使い、コンテキスト長262144、GPUレイヤー数99、MTP関連オプションを指定する。必要な実メモリや対応GPU、各量化での実行可否はカードから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのLinux例では、pciutils、build-essential、CMake、curl、libcurl4-openssl-devを導入し、ggml-org/llama.cppを取得してCUDA有効でビルドする。続いてカード記載のモデルファイルを指定し、`llama-cli -m <モデルファイル> -ngl 99 -c 262144 -fa on -np 1 --spec-type draft-mtp --spec-draft-n-max 6`の形式で実行する。これはカードに掲載された手順であり、実機での実行は確認していない。

## 変更履歴

- 2026-12-15: 初回登録
