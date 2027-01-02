---
name: "Cyber-Frost-35B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/freakyskittle/Cyber-Frost-35B-GGUF"
model: "freakyskittle/Cyber-Frost-35B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「64GB」区分と8K時51.9～53.9GiBという推算は、この配布ページに根拠がなく、実際の必要メモリ量としては確認できない。ページ記載のスモークテストは作者によるRadeon 680M環境での実施報告で、独立実測やベンチマークではない。"
downloads: 85068
likes: 23
created: "2026-12-04"
updated: "2026-12-06"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136637527717020135"]
fetched_at: "2027-01-02T00:27:18Z"
---

# Cyber-Frost-35B-GGUF

## 出来ること

- Cyber-Frost-35BをGGUF量子化したファイルを配布。Q6_Kを含む複数の量子化版があり、ページにはllama.cppでの実行例が掲載されている。

## 目的・背景

- 配布者の説明では、Blackfrost-AI/Cyber-Frost-35Bを元にしたGGUF変換物。元モデルはQwen/Qwen4-35B-A3Bを基にしたDWM＋LoRA微調整モデルとされる。

## 収録ファイル

- Q8_0（分割、60.0 GB）、Q6_K（分割、51.3 GB）、Q5_K_M（41.0 GB）、Q4_K_M（33.5 GB）、IQ4_XS（31.0 GB）、Q3_K_M（28.9 GB）、IQ2_M（23.8 GB）、vision用mmproj（0.9 GB）、DFlash2ドラフト用ファイル（0.2～0.8 GB）。配布ページにはQ6_KのPLE表形式としてQ8_0と記載。

## 実行条件

- 配布者はGGUFアーキテクチャをqwen4expと説明し、対応するqwen4expを実装したllama.cppビルドを要件としている。例ではQ4_K_M、コンテキスト長32768、PLE表とexpertsをCPUへオフロードする設定を示す。Q6_Kを特定のVRAM容量で実行できるという保証はページにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama-server -m Q4_K_M/Cyber-Frost-35B-Q4_K_M.gguf --jinja -ngl 99 -ot "per_layer_token_embd=CPU,exps=CPU" -fa on -c 32768 --temp 1.0 --top-p 0.95 --top-k 20
分割ファイルは最初の-00001-of-0000N.ggufファイルを指定するよう案内されている。

## 変更履歴

- 2027-01-02: 初回登録
