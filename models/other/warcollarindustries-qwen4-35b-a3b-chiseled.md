---
name: "Qwen4-35B-A3B Chiseled"
genre: "other"
url: "https://huggingface.co/WarCollarIndustries/Qwen4-35B-A3B-Chiseled"
model: "WarCollarIndustries/Qwen4-35B-A3B-Chiseled"
license: "Apache-2.0（モデルカードのベースモデル表記）"
flags: ["unverified"]
risk_notes: "評価値は配布元の報告。独立検証は確認していない。日本語の対応範囲は不明。"
downloads: 171
likes: 17
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134140562207125511"]
fetched_at: "2026-12-22T13:52:41Z"
---

# Qwen4-35B-A3B Chiseled

## 出来ること

- テキスト・画像を入力し、テキストを生成する。配布元によると推論量を high、xhigh、low、off から選択できる。

## 目的・背景

- Qwen4-35B-A3B を基に、不要な拒否と出力トークンの削減を目指したモデル。配布元の BF16 評価では822問を各5回実行し、正答率はベース82.92%、Swift 84.28%、Chiseled 83.72%。Swift比で出力トークン14.2%減。正常な650件で拒否判定0件だった一方、25件はトークン上限に到達。数学・コーディングの一部と事実性評価では悪化を報告している。

## 収録ファイル

- 対象リポジトリには BF16 と FP8 の Safetensors がある。カード記載のサイズは約106 GiBと56 GiB。いずれも画像入力と MTP を含む。

## 実行条件

- 配布元の Linux/vLLM 手順は Qwen4 対応ビルドを使用。BF16 の例はGPU 2台、FP8 の例は H100 80 GB 1台。コンテキストと実行時の追加メモリが必要。リモートコードを許可する前に tokenizer のコードを確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順では Hugging Face CLI で重みを取得し、vLLM で chiseled という名前で起動する。ローカルの /v1/chat/completions に messages と reasoning_effort を指定して問い合わせる。詳細なコマンドは配布元モデルカードを参照。

## 変更履歴

- 2026-12-22: 初回登録
