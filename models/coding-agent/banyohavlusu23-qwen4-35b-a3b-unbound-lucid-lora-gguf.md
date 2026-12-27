---
name: "Qwen4-35B-A3B-Unbound-Lucid LoRA (GGUF)"
genre: "coding-agent"
url: "https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Unbound-Lucid-LoRA-GGUF"
model: "banyohavlusu23/Qwen4-35B-A3B-Unbound-Lucid-LoRA-GGUF"
license: "apache-2.0"
downloads: 656
likes: 5
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "誤った関数・設定の生成を抑えるという効果とベンチマーク値は作者による報告で、独立した再現確認はない。関連ページでは評価条件として同一の保留ケース各64件などが記載されているが、実環境での有効性は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131574675507667430"]
fetched_at: "2026-12-27T13:47:49Z"
---

# Qwen4-35B-A3B-Unbound-Lucid LoRA (GGUF)

## 出来ること

- Qwen4-35B-A3B-UnboundのGGUFに重ねて使う、14 MBのrank-8 attention LoRA。配布ページはUnbound GGUFの任意の量子化版で使えると説明し、llama.cppでの適用例を掲載している。

## 目的・背景

- 対象が見つからない場面で、近い名前へ勝手に置き換えたり、存在しないものを補って回答したりする挙動を抑える目的で作られたと作者は説明している。効果の評価値は作者の報告であり、独立した検証結果ではない。

## 収録ファイル

- 配布ページに14 MBのLoRA（GGUF）を掲載。モデルページ上のライセンス表示はApache-2.0。

## 実行条件

- 配布ページの例はllama-serverで、Unbound GGUFの先頭シャードを -m に指定し、このLoRAを --lora に指定して --jinja を付ける。必要なハードウェア条件は配布ページに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 例: llama-server -m Qwen4-35B-A3B-Unbound-Q4_K_M-00001-of-00002.gguf --lora Qwen4-35B-A3B-Unbound-Lucid-LoRA.gguf --jinja。手元に対応するUnbound GGUFが必要。

## 変更履歴

- 2026-12-27: 初回登録
