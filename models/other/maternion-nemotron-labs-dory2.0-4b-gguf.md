---
name: "NVIDIA Nemotron Labs Dory 2.0 4B GGUF (maternion配布)"
genre: "other"
url: "https://huggingface.co/maternion/Nemotron-Labs-Dory2.0-4B-GGUF"
model: "maternion/Nemotron-Labs-Dory2.0-4B-GGUF"
license: "other"
downloads: 29470
likes: 18
created: "2026-12-22"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "この配布元のモデルカードでは、llama.cpp対応版は通常リリースに未収録で、指定ブランチとコミットでのビルドが必要とされている。記載された手順・配布ファイルの実機動作は独立検証していない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2136270986693820751"]
fetched_at: "2026-12-25T19:01:37Z"
---

# NVIDIA Nemotron Labs Dory 2.0 4B GGUF (maternion配布)

## 出来ること

- 配布元の説明では、4Bパラメータのテキスト生成・推論モデルをGGUF形式で利用できる。量子化ファイルはQ4_K_MからBF16まで複数掲載されている。モデルカードはllama.cpp、Ollama、vLLM等での利用例を載せ、ローカルのOpenAI互換サーバーとして起動する例も示す。NVIDIAは推論時のループ数を1〜4に調整できる設計を説明している。

## 目的・背景

- NVIDIA公式モデルカードでは、Dory2.0を共有層を反復適用するGDP・attention系の4B言語モデルと説明し、ループ数を変えて推論計算量を調整できるとしている。maternionの配布物は公式BF16モデルをGGUFにしたものと記載されている。

## 収録ファイル

- モデルカード掲載のGGUF: Q4_K_M（2.76 GB）、Q4_K_XL（2.92 GB）、Q5_K_S（3.08 GB）、Q5_K_M（3.24 GB）、Q6_K_XL（3.62 GB）、Q8_K_XL（4.40 GB）、BF16（8.24 GB）。各ファイル名は配布ページを参照。

## 実行条件

- 配布元の手順には、llama.cppの指定ブランチ・コミットを使うmacOS Apple Silicon向けMetalビルド、またはLinuxと対応NVIDIA GPU・ドライバー・CUDA toolkitを使うビルド例がある。GGUFをビルド先に置き、サーバー起動時にループ数などを指定する。モデルカードは対応言語を英語と記載。必要メモリは量子化ファイルサイズだけでは確定せず、コンテキスト長や実行設定にも依存する。

対応言語: モデルカードで明示されている対応自然言語は英語。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16）
日本語対応: 日本語対応は公式モデルカードで確認できず、対応・非対応は不明。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16）

## 使い方

- 配布元の案内例では、llama.cppのDory2.0対応ソースをビルドしてGGUFを配置し、`llama-server`を起動する。`--override-kv`で`dory2.num_loops`を1〜4に設定でき、KVキャッシュ方式も指定できる。サーバーの準備後は同じマシンからローカルのチャットUIを利用する例がある。具体的なビルドコマンドと設定値は配布ページを参照。

## 変更履歴

- 2026-12-25: 初回登録
