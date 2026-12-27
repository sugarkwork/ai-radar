---
name: "Swift Qwen4-35B-A3B MLX 4bit"
genre: "other"
url: "https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-MLX-4bit"
model: "ukisai/Swift-Qwen4-35B-A3B-MLX-4bit"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードによると、標準MLX-LMはqwen4_moeをまだ読み込めず、推論にはUkisAIのSwift MLX runtimeが必要。モデルカード記載のベンチマーク値は元のsafetensorsチェックポイントで測定され、このMLX版の測定値ではない。"
downloads: 11445
likes: 17
created: "2026-12-10"
updated: "2026-12-18"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131667947630514235"]
fetched_at: "2026-12-27T11:44:24.350070+00:00"
---

# Swift Qwen4-35B-A3B MLX 4bit

## 出来ること

- Swift Qwen4-35B-A3BをApple Silicon向けにMLX形式の4bit量子化で配布するモデル。モデルカードは視覚塔の重みも含む構成と説明している。性能に関するカード上のベンチマーク結果は元のsafetensorsチェックポイントでの測定で、この配布版の結果ではない。

## 目的・背景

- Swift Qwen4-35B-A3BのMLX版をApple Siliconで利用するための量子化チェックポイント。カード記載では、線形重みをグループサイズ64の4bit affine MLX形式で格納し、ゲートなど一部の重みは8bit、埋め込みや正規化層などはBF16としている。

## 収録ファイル

- モデルカード記載のチェックポイント全体は33.85 GBで、重みのsafetensors shard 8個に加えて、ルートの設定、インデックス、tokenizer、モデルコード等が必要。ネイティブのMLX safetensors形式で、BF16のMTP speculative-draft headと、llama.cpp互換のマルチモーダル projector GGUFも同梱すると説明されている。

## 実行条件

- Apple Silicon向け。モデルカードによると、qwen4_moeは公開MLX-LMモデルレジストリに含まれず、標準のMLX-LMではまだ読み込めないため、推論にはUkisAIのSwift MLX runtimeを使う。必要メモリ量や具体的な対応macOS・runtime版はカードで確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の取得例: `hf download ukisai/Swift-Qwen4-35B-A3B-MLX-4bit --local-dir Swift-Qwen4-35B-A3B-MLX-4bit`。全ファイルを取得して利用する。標準MLX-LM用のロード検証済み例は、対応が提供され次第追加予定とされている。

## 変更履歴

- 2026-12-27: 初回登録
