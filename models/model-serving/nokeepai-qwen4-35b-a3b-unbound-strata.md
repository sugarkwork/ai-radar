---
name: "Qwen4-35B-A3B-Unbound v2.0 (Strata)"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Strata"
model: "nokeepai/Qwen4-35B-A3B-Unbound-Strata"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布者は、このモデルが有害な指示にも応答すると説明している。エンドユーザー向け公開やツール接続時は、独立したモデレーションと承認チェックを用意するよう案内されている。性能・実行確認の記載は配布者による報告で、独立検証ではない。"
downloads: 301876
likes: 85
created: "2026-12-07"
updated: "2026-12-26"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aiaicreate/status/2131034973675417924"]
fetched_at: "2026-12-28T00:41:27Z"
---

# Qwen4-35B-A3B-Unbound v2.0 (Strata)

## 出来ること

- Qwen4-35B-A3B-Unbound v2.0のStrata形式重みを配布。Compact（10.70 GiB）、Balanced（21.08 GiB）、Ultra（26.15 GiB）とMTP（0.35 GiB）の各ファイルが案内されている。配布者はVision、tokenizer、PLEテーブルも同梱対象として説明している。

## 目的・背景

- 配布者によると、Qwen/Qwen4-35B-A3Bを基に独自の重み編集・事後学習工程で再構築したモデル。編集アルゴリズム、学習レシピ、独自データセットは公開していないと説明している。

## 収録ファイル

- モデルカードにBalanced、Compact、MTP、UltraのStrataファイル、PLEテーブル、Vision、tokenizer、scriptsが記載されている。カード記載の合計容量は58.28 GiB。

## 実行条件

- Strata Runtimeを使う手順が案内されている。Balanced本体は21.08 GiB。OSや最低RAM/VRAMなどの具体的な要件は、この配布ページの確認範囲では明記を確認できなかった。

対応言語: 配布者がStrata runtimeのスモークテスト成功を報告した言語は英語、ドイツ語、日本語。これはテスト対象の記載であり、対応言語全体の網羅リストではない。（出典: https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Strata/blob/main/README.md）
日本語対応: 日本語はStrata runtimeのライブスモークテスト対象として配布者が成功を報告。独立検証ではない。（出典: https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Strata/blob/main/README.md）

## 使い方

- モデルカードのQuickstartでは、Hugging Face CLIの`hf download`で`--revision v2.0`を指定し、Balancedファイル、PLE-Q4 GGUF、tokenizer、scriptsを取得する例が示されている。配布者はStrata runtimeのライブスモークテスト成功を報告しているが、独立した実行確認ではない。

## 変更履歴

- 2026-12-28: 初回登録
