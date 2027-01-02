---
name: "Qwen 4 35Bのローカル実行例とllama.cpp起動設定"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1ydu5el/qwen_4_35b_is_amazing/"
published: "2026-12-05"
flags: ["unverified"]
risk_notes: "速度・VRAM・MTP受理率は投稿者が示した環境での報告で、独立実測ではありません。コマンドと設定の現在の互換性、記載環境以外での再現性は未確認です。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130136553154363841"]
fetched_at: "2027-01-02T07:52:55.043039+00:00"
---

# Qwen 4 35Bのローカル実行例とllama.cpp起動設定

## テーマ

- Qwen4-35B-A3Bをllama.cppでローカル実行し、OpenCodeから使うための投稿者環境・起動コマンド例。

## 著者の主張

- コメント投稿者は、RTX 3070 Ti Laptop（VRAM 8GB）、Ryzen 9 6900HX、RAM 32GB環境で、UD-IQ4_XSの2 shard構成を使用したと説明。提示した設定では、ウォーム時の生成速度は約28〜30 tok/s、VRAM使用量は約7975 MiB、コンテキスト長は131072。投稿者は、MTP draft設定、MoE expert cache、メモリマップ等を含むllama-server起動コマンドと、--timeout 3600が必要だった理由を記載している。これらは投稿者自身の環境・観測についての報告。

## 裏取り・注意点

- 投稿内に起動コマンドと各設定の説明があり、手順資料として参照可能。AIRについては公式READMEが、OpenAI互換クライアント向けの単一HTTPエンドポイント、モデル別キュー、優先度・容量に応じたスケジューリングを説明している。ただし、Reddit投稿者の性能値やコマンドの再現性を独立に検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿とコメント: https://www.reddit.com/r/LocalLLaMA/comments/1ydu5el/qwen_4_35b_is_amazing/
AIR公式README: https://github.com/ArborealML/Inference-Router

## 変更履歴

- 2027-01-02: 初回登録
