---
name: "EKA-1-GGUF"
genre: "other"
url: "https://huggingface.co/soketlabs/EKA-1-GGUF"
model: "soketlabs/EKA-1-GGUF"
license: "apache-2.0"
downloads: 2734
likes: 6
created: "2026-12-08"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "投稿にあるVRAM別の必要容量は投稿者による推算で、配布ページ上の実機測定ではありません。メモリ要件は実行環境や設定により変わります。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2137334236101128312"]
fetched_at: "2027-01-02T00:29:48.715818+00:00"
---

# EKA-1-GGUF

## 出来ること

- EKA-1のGGUF量子化モデルをllama.cppで利用できます。配布ページにはBF16、Q8_0、Q5_K_Mのファイルと、CLIおよびOpenAI互換サーバーでの起動手順があります。

## 目的・背景

- EKA-1は数学・コード・推論を対象とするテキストモデルとして紹介されています。配布ページの説明では、Mamba-2、Latent Mixture-of-Experts、Multi-Latent Attentionを組み合わせた26.3Bパラメータのモデルで、トークンごとの有効パラメータは3.6B、コンテキスト長は64Kです。

## 収録ファイル

- 配布ページにはEKA-1-bf16.gguf（50.6 GB）、EKA-1-Q8_0.gguf（26.9 GB）、EKA-1-Q5_K_M.gguf（20.3 GB）が掲載されています。チャットテンプレートは各ファイルに埋め込まれていると説明されています。

## 実行条件

- 配布ページの手順では、現行のupstream llama.cppにekaアーキテクチャの対応がまだ含まれていないため、指定コミット8e821c729に配布パッチを適用してビルドします。CUDA、CPUのみ、macOS向けMetalのビルド例が記載されています。GPUへの全レイヤー配置には十分なメモリが必要で、-ngl allを省略すると利用可能な範囲でGPUへ配置し残りをCPUで実行すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、Hugging Face CLIでGGUFファイルとパッチを取得し、llama.cppの指定コミットをチェックアウトしてパッチを適用後にビルドします。起動例はllama-cli -m EKA-1-Q5_K_M.gguf -ngl all -c 65536 --jinja --temp 0.7 --top-p 1.0です。64Kを超えるコンテキストの例として、131072トークンでは-c 131072と--rope-scale 32を指定しています。

## 変更履歴

- 2027-01-02: 初回登録
