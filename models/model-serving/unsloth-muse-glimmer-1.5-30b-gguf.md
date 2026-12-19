---
name: "Muse Glimmer 1.5 30B GGUF（Unsloth配布）"
genre: "model-serving"
url: "https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF"
model: "unsloth/Muse-Glimmer-1.5-30B-GGUF"
license: "apache-2.0"
downloads: 0
likes: 111
created: "2026-12-18"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "17GBはUnslothがMuse Glimmer 1.0の短い会話を基に示した4-bitのRAM+VRAM目安で、1.5の全条件での必要量や実測値ではない。画像・動画ではmmprojとKV cache分の追加メモリが必要で、長いコンテキストもメモリを多く使う。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/UnslothAI/status/2134060308536914140"]
fetched_at: "2026-12-19T04:14:03Z"
---

# Muse Glimmer 1.5 30B GGUF（Unsloth配布）

## 出来ること

- Unslothのモデルカードは、Muse Glimmer 1.5をコーディングやエージェント用途向けの約30Bの視覚対応モデルと説明し、テキスト・画像・動画入力とテキスト出力を記載している。ベンチマーク値や機能説明はMetaおよび配布者の記載であり、この候補についての独立実測ではない。

## 目的・背景

- Meta Superintelligence Labs作成のMuse Glimmer 1.5を、UnslothがGGUF形式で配布するモデルリポジトリ。Unslothはローカル推論向けの量子化ファイルと実行案内を掲載している。

## 収録ファイル

- 配布ページには複数の量子化形式が掲載されている。Unslothガイドの例はUD-Q4_K_XLのGGUFと、画像・動画入力用のmmprojファイル。モデルファイルの容量や収録状況は配布ページ上で確認すること。

## 実行条件

- Unslothは4-bitのRAM+VRAM目安を17GBとするが、これはMuse Glimmer 1.0の短い会話に基づく推定である。UnslothガイドはmacOS、Windows、LinuxでのUnsloth Desktop利用と、llama.cppでの実行例を案内している。初期コンテキスト長として8192を推奨し、画像・動画入力には対応ビルドとmmprojが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Unslothのllama.cppガイド例では、まずllama.cppを導入・ビルドし、`./llama.cpp/llama-cli -hf unsloth/Muse-Glimmer-1.5-30B-GGUF:UD-Q4_K_XL --temp 1.0 --top-p 0.95 --top-k 64` を実行する。`-hf`利用時は4-bitモデルと対応する視覚プロジェクターを自動取得すると記載されている。手順は配布者の文書に基づき、ここでは実機での動作確認をしていない。

## 変更履歴

- 2026-12-19: 初回登録
