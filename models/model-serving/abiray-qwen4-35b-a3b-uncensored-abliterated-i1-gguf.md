---
name: "Abiray Qwen4-35B-A3B Uncensored Abliterated i1 GGUF"
genre: "model-serving"
url: "https://huggingface.co/Abiray/Qwen4-35B-A3B-Uncensored-abliterated-i1-GGUF"
model: "Abiray/Qwen4-35B-A3B-Uncensored-abliterated-i1-GGUF"
license: "apache-2.0"
downloads: 369567
likes: 40
created: "2026-12-04"
updated: "2026-12-04"
flags: ["unverified"]
risk_notes: "投稿者が紹介する70問の比較スコアと評価条件は、対象モデルのモデルカードでは確認できず、ここでは裏付けられていない。モデルカード中の上流モデル評価値はOpenUncensoredによる別モデルの報告であり、このGGUF版の独立実測ではない。必要な実メモリ量は利用環境や設定による。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/wquguru/status/2129430894322794936"]
fetched_at: "2026-12-15T07:46:22.107805+00:00"
---

# Abiray Qwen4-35B-A3B Uncensored Abliterated i1 GGUF

## 出来ること

- Qwen4-35B-A3B由来の視覚入力対応GGUF量子化モデル。モデルカードには画像入力用BF16 mmprojファイルとMTP投機デコード用設定の記載がある。作者の説明では、この版はOpenUncensoredモデルを基にimatrix校正して量子化したもの。

## 目的・背景

- モデルカードによると、OpenUncensored/Qwen4-35B-A3B-Uncensoredを元にAbirayが量子化したモデル。Q4_K_Mは36.0 GBと記載され、カードは標準的な4-bitの推奨設定としている。実際の必要メモリは利用条件に依存する。

## 収録ファイル

- モデルカード記載のGGUF: IQ3_M (27.7 GB)、IQ4_XS (31.0 GB)、Q4_K_M (36.0 GB)、Q5_K_M (40.9 GB)、Q6_K (51.1 GB)。画像入力用のBF16 mmproj (903 MB)も掲載。

## 実行条件

- モデルカードにはllama.cpp、vLLM、Ollamaなどでの利用例がある。llama.cppの例はmacOS/Linux、WindowsのWinGet、ソースビルド、Dockerを案内。利用可能なメモリや必要な設定は環境による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのllama.cpp例: `llama serve -hf Abiray/Qwen4-35B-A3B-Uncensored-abliterated-i1-GGUF:Q4_K_M` でローカルサーバーを起動。または `llama cli -hf Abiray/Qwen4-35B-A3B-Uncensored-abliterated-i1-GGUF:Q4_K_M` でCLI推論する。カードにはmmprojを指定したllama-cliの思考モード・非思考モード設定例も掲載されている。実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
