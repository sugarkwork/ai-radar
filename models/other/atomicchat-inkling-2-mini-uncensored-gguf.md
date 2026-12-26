---
name: "AtomicChat Inkling-2-Mini Uncensored GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF"
model: "AtomicChat/Inkling-2-Mini-Uncensored-GGUF"
license: "apache-2.0"
downloads: 6485866
likes: 1418
created: "2026-11-20"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "KLD・top-1および実行速度・VRAMの数値は配布者または引用された利用者の測定で、独立検証ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124284750504640568"]
fetched_at: "2026-12-27T00:00:00+09:00"
---

# AtomicChat Inkling-2-Mini Uncensored GGUF

## 出来ること

- 配布者の説明では、Inkling-2-Miniの拒否方向を抑える編集を適用したGGUFモデルを利用できる。編集済みGGUFのほか、ベースモデル用LoRAとvision projectorも掲載されている。ベースモデルはテキストと画像入力に対応すると配布ページに記載。

## 目的・背景

- AtomicChatによるInkling-2-Miniのuncensored版。配布者は、拒否動作を抑える編集を行い、元のBF16モデルとのKLDおよびtop-1を中立コーパスで比較したとしている。これは配布者の評価結果であり、独立検証ではない。

## 収録ファイル

- 配布ページにはAD-Q4_K、AD-IQ3_S、AD-IQ2_MのGGUF、Inkling-2-Mini-Uncensored-LoRA.gguf、vision projectorが記載されている。ページ上の代表ファイル表では、GGUFの容量はそれぞれ16.53 GB、13.34 GB、8.67 GB。追加の量子化ファイルもリポジトリに掲載されている。

## 実行条件

- 配布ページによると、現在のGGUFはllama.cppのmerged Inkling 2 loop architectureを使用し、llama.cpp b12600以降と同アーキテクチャへの対応が必要。GGUFの例ではvision projectorを指定してllama-serverを起動する。必要なVRAMは選択する量子化、コンテキスト長、設定などに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例: `./build/bin/llama-server -m Inkling-2-Mini-Uncensored-AD-Q4_K.gguf --mmproj mmproj-Inkling-2-Mini-Uncensored-F16.gguf --jinja -c 32768 -ngl 99`。別案として、ベースリポジトリのGGUFにLoRAを適用する方法が記載されている。

## 変更履歴

- 2026-12-26: 初回登録
