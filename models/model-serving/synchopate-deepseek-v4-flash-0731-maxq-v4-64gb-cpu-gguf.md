---
name: "DeepSeek-V4-Flash-0731-MaxQ-v4-64GB-CPU-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Synchopate/DeepSeek-V4-Flash-0731-MaxQ-v4-64GB-CPU-GGUF"
model: "Synchopate/DeepSeek-V4-Flash-0731-MaxQ-v4-64GB-CPU-GGUF"
license: "mit"
flags: ["unverified"]
risk_notes: "作者はZen 5 16コア・GPUなしの速度を報告しているが、独立した実機検証ではない。モデルカードはCPU実行に空きRAM 61 GiB以上を目安として記し、60 GiB制限下ではページ再読込が発生すると説明している。"
downloads: 1057
likes: 3
created: "2026-11-15"
updated: "2026-11-20"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/0x0SojalSec/status/2129947826549604672"]
fetched_at: "2026-12-15T07:45:21Z"
---

# DeepSeek-V4-Flash-0731-MaxQ-v4-64GB-CPU-GGUF

## 出来ること

- DeepSeek-V4-Flash-0731を基にしたGGUF形式の量子化モデル。モデルカードにはllama-modchip v3.1.1を使う導入手順、ローカルサーバー起動例、対話実行例がある。作者はApple Metal、NVIDIA CUDA、Vulkan、ARM64 NEON、x86-64 AVX2/AVX-512との互換性を記載している。

## 目的・背景

- 作者は、限られたメモリの環境でDeepSeek-V4-Flash-0731を動かすための64 GB級CPU向けチェックポイントとして説明している。モデルカード上のチェックポイント容量は約57.99 GiB。

## 収録ファイル

- Hugging FaceリポジトリにGGUFの分割ファイル3点とSHA256SUMSが掲載されている。

## 実行条件

- モデルカード記載の手順はllama-modchip v3.1.1以降を必要とする。作者は空きRAM 61 GiB以上をゼロ再読込での実行目安とし、厳密な60 GiB上限ではファイルページの再読込が起きると報告している。CPU速度の測定は作者報告であり、独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Linux/macOSでは作者が案内するllama-modchipリポジトリを取得し、`./install.sh --preset dsv4-maxq`、続けて`./modchip chat`を実行する手順がモデルカードに掲載されている。Linux x86_64向けにはAVX2またはAVX-512のポータブルバイナリを選び、チェックサムを確認してから、モデルカード記載のコマンドでGGUFを取得しサーバーを起動する方法も示されている。ここに記したのは出典掲載の手順であり、実行確認済みという意味ではない。

## 変更履歴

- 2026-12-15: 初回登録
