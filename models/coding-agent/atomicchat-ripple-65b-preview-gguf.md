---
name: "Ripple-65B-Preview-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/AtomicChat/Ripple-65B-Preview-GGUF"
model: "AtomicChat/Ripple-65B-Preview-GGUF"
license: "apache-2.0"
downloads: 61032
likes: 61
created: "2026-11-04"
updated: "2026-12-30"
flags: []
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2137334236101128312"]
fetched_at: "2027-01-02T00:30:07Z"
---

# Ripple-65B-Preview-GGUF

## 出来ること

- Ricursive IntelligenceのRipple-65B PreviewをGGUF形式で配布するリポジトリ。配布者は元モデルを65Bのdenseモデルで、agentic coding向けに事後学習したものと説明している。AtomicChatの量子化比較では、AD-IQ4_XSは38.7 GB、4.78 bpw、mean KLD 0.0149。比較対象の通常Q4_K_Mは38.8 GB、mean KLD 0.0380。これらは配布者が記載した評価で、同資料ではBF16重みとの次トークン分布・選択の比較としている。

## 目的・背景

- Ripple独自のモデルアーキテクチャをllama.cppで扱うためのGGUF配布と利用案内。配布者の説明では、llama.cppへの対応はPR #31692で取り込まれ、b12167以降は追加パッチなしで読み込める。

## 収録ファイル

- BF16から複数の量子化GGUFを掲載。AD-IQ4_XSは38.7 GB、AD-Q4_K_Mは40.4 GB、通常Q4_K_Mは38.8 GBなど。ファイル容量と各量子化の評価値はモデルカードの表を参照。

## 実行条件

- モデルカードはllama.cpp b12167以降を案内し、GPU向けビルド例としてCUDA有効のCMake設定を掲載。AD-IQ4_XSの推奨ハードウェア欄は48 GB級としており、コンテキストを長くするとKV cache用メモリが追加で必要と説明。実際の必要量は設定や実行環境で変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例では、llama.cppをb12167以降にし、GGUFを`llama-server -m Ripple-65B-Preview-AD-Q4_K_M.gguf --jinja -c 32768 -ngl 99`で起動する。チャットテンプレートにツール用記法と`<think>`が含まれるため`--jinja`を付ける手順。Hugging Faceの利用案内には、`llama serve -hf AtomicChat/Ripple-65B-Preview-GGUF:Q4_K_M`の例もある。

## 変更履歴

- 2027-01-02: 初回登録
