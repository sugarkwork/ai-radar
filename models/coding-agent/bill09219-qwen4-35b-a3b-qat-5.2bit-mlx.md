---
name: "Qwen4-35B-A3B-QAT-5.2bit-MLX"
genre: "coding-agent"
url: "https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX"
model: "Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX"
license: "apache-2.0"
downloads: 5584
likes: 16
created: "2026-12-06"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "ベンチマーク値や量子化・学習に関する効果はモデルカード作者の報告で、独立した再現確認はありません。48 GB以上のApple Silicon向けという記載がありますが、他の環境での適合性はモデルカードから確定できません。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130153906256687347"]
fetched_at: "2027-01-02T04:00:38.368530+00:00"
---

# Qwen4-35B-A3B-QAT-5.2bit-MLX

## 出来ること

- モデルカードでは、Apple Silicon向けMLXチェックポイントとして、エージェント型コーディングや画像を含むマルチモーダル用途を想定すると説明されています。MLXを使った読み込み・画像入力の例と、mlx-lmのローカルOpenAI互換サーバーを起動する例があります。

## 目的・背景

- 作者は、Apple Silicon上で長いコンテキストやコーディング用途を想定した、Qwen/Qwen4-35B-A3Bベースの量子化対応学習済みチェックポイントとして公開しています。目的や性能に関する説明はモデルカード作者の記述です。

## 収録ファイル

- モデルカードはSafetensorsの10シャード構成と説明し、総サイズを34.47 GiBと記載しています。

## 実行条件

- モデルカードの推奨条件はApple Silicon、48 GB以上のユニファイドメモリです。mlx-vlmまたはmlx-lmを使う手順が示されています。別環境での実行条件はカードの記載から確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはmlx-vlmのload/generateを使う画像入力例と、uvでmlx-lmを導入して `mlx_lm.server --model "Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX"` を起動する例があります。後者ではローカルのOpenAI互換APIサーバーとして使う設定例も掲載されています。

## 変更履歴

- 2027-01-02: 初回登録
