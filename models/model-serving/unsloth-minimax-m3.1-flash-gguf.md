---
name: "MiniMax-M3.1-Flash-GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/MiniMax-M3.1-Flash-GGUF"
model: "unsloth/MiniMax-M3.1-Flash-GGUF"
license: "other"
downloads: 50581
likes: 70
created: "2026-10-23"
updated: "2026-10-26"
flags: ["unverified"]
risk_notes: "投稿者は2-bit版のサイズを143.9GB、評価でのtop-1 token agreementを91.5%と述べているが、モデルカード本文ではこの数値を確認できなかった。数値と実用上の効果は投稿者の主張として扱い、独立した再現結果とはみなさない。モデルカードの実行手順も実機では未検証。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/MiniMax_AI/status/2114815625310933277"]
fetched_at: "2026-12-15T08:22:37.558126+00:00"
---

# MiniMax-M3.1-Flash-GGUF

## 出来ること

- MiniMaxのM3.1-FlashをGGUF形式で量子化したモデル。モデルカードは、テキスト・画像・動画を入力しテキストを出力するマルチモーダルMoEモデルと説明している。llama.cppでローカルのOpenAI互換サーバーを起動する手順も掲載されている。

## 目的・背景

- 配布者Unslothは、Dynamic GGUFによりモデルのメモリ使用量を抑えてローカル実行しやすくすることを目的として紹介している。投稿にある2-bit版143.9GB、91.5%のtop-1 token agreementは投稿者の説明であり、モデルカード本文では数値を確認できていない。

## 収録ファイル

- 複数の量子化GGUFを収録。モデルカード記載の例ではUD-IQ2_XXSが135 GB、UD-Q2_K_XLが144 GB、UD-Q4_K_XLが249 GB。DSpark用のQ8_0ドラフトファイルは約2.1 GBで、対応する本体GGUFと組み合わせて使う説明がある。

## 実行条件

- モデルカードはllama.cppのmacOS/Linux、Windows向け導入手順を掲載し、ローカルサーバー・CLI実行を案内している。vLLM、Ollama、Docker Model Runner等の手順も掲載。必要メモリや実際の性能は量子化形式、コンテキスト長、サービング設定、利用ハードウェアに左右される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh`、Windowsでは `winget install llama.cpp` を実行し、続けて `llama serve -hf unsloth/MiniMax-M3.1-Flash-GGUF:UD-Q4_K_XL` でサーバーを起動する。CLIで直接実行する例は `llama cli -hf unsloth/MiniMax-M3.1-Flash-GGUF:UD-Q4_K_XL`。これらはモデルカードに記載された手順で、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
