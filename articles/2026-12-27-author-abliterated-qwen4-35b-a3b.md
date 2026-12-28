---
name: "Abliterated Qwen4-35B-A3Bと元モデルの自作クイズ比較"
genre: "eval"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yv0117/quiz_results_on_abliterated_qwen435ba3b_vs/"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "標準ベンチマークではなく投稿者作成のクイズによる結果。投稿者はQwen4の2モデルが同じ合計点だったと報告しているが、両者の量子化ファイルは異なり、投稿者自身も質問の選定や採点の限界を記載している。結果は投稿者の報告であり、独立した再現確認はない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137520962857779470"]
fetched_at: "2026-12-28T14:45:30.943137+00:00"
---

# Abliterated Qwen4-35B-A3Bと元モデルの自作クイズ比較

## テーマ

- Abliterated版と元のQwen4-35B-A3B、およびQwen3.5-9B abliterated版を、自作クイズで比較した投稿。

## 著者の主張

- 投稿者によると、推論をオフにして各質問を3回実行した合計は、Qwen4-35B-A3Bのabliterated版と元モデルがともに471/537（88%）、Qwen3.5-9B abliterated版が300/537（56%）。Qwen4の2モデルでは大きな差を確認できず、9Bは回答のばらつきが大きかったと述べている。

## 裏取り・注意点

- 投稿者は、クイズが標準ベンチマークではないこと、Quiz 2の作成にGeminiを使ったこと、採点にClaudeを含むAI支援を使ったことを明記。全モデルで同じサンプリング設定（temperature 1.0、top_p 0.95、top_k 20、presence penaltyなし）を使った一方、Qwenの推奨するthinking-off設定とは異なり、9Bでは537回答中62件が6kトークン上限に達したとのこと。また、Qwen4の比較対象は異なるQ4_K_M量子化ファイルで、元の9Bは未テスト。記載された結果と条件は投稿者の報告であり、独立検証は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者本人のReddit投稿。

## 変更履歴

- 2026-12-28: 初回登録
