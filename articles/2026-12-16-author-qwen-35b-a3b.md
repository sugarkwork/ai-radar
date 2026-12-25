---
name: "Qwen 35B-A3Bの実務利用とエージェント設定に関する経験談"
genre: "coding-agent"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1ylyodi/experienced_vibecoders_opinion_on_qwen_35ba3b_is/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "本文ではQwen 35B-A3BとQwen4 35B-A3Bの表記が混在する。比較対象の厳密な版、速度測定条件、再現可能なベンチマークは本文から確定できない。コメントの設定例は投稿者ごとの報告であり、対象エンジンの版や設定の互換性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133488642026803661"]
fetched_at: "2026-12-25T05:40:13.895869+00:00"
---

# Qwen 35B-A3Bの実務利用とエージェント設定に関する経験談

## テーマ

- ローカルの35B-A3B系モデルをコーディングエージェントで使う際の計画の粒度、ハーネス、量子化や推論設定に関する経験談。

## 著者の主張

- 著者は小型モデルに複雑な作業を任せる際、作業の複雑さに応じて計画を細分化し、PiやHermesなどのハーネスを用途に合わせて調整することを勧めている。Basalt/strataの生成速度についても好意的に述べる。コメントでは、別の利用者がreasoning-preserveを有効にした設定例と推論強度を変えた比較を掲載している。

## 裏取り・注意点

- 本文とコメントの存在、設定例の記載をRedditで確認。コメントには、同じ履歴・temperature 0・seed 314459で推論強度を変えたとする比較がある。別の利用者から異なる結果も報告されている。性能差の原因を推論エンジンや設定に限定する根拠は確認できず、モデル版やハーネスの違いも考慮が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit r/LocalLLaMA、u/Rozzemakの投稿およびコメント欄。公開日2026-12-16。投稿メタデータは https://www.reddit.com/r/LocalLLaMA/comments/1ylyodi/experienced_vibecoders_opinion_on_qwen_35ba3b_is/.json で確認。

## 変更履歴

- 2026-12-25: 初回登録
