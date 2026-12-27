---
name: "Qwen4-35b: enable_thinking `false` is honestly underrated"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yhsl55/qwen435b_enable_thinking_false_is_honestly/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "作業時間が50–75%短縮したという数値とベンチマーク値は投稿者の記述で、独立検証されていない。ベンチマーク値の対応関係も投稿本文だけでは明確でない。公式資料は切替機能を説明しているが、この投稿の速度・品質上の効果を裏付けてはいない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131676309759656139"]
fetched_at: "2026-12-27T10:48:50.637218+00:00"
---

# Qwen4-35b: enable_thinking `false` is honestly underrated

## テーマ

- Qwen4-35B-A3Bで、通常のDevOps／Web開発作業では思考モードをオフにし、複雑な判断が必要な作業ではオンにするという使い分けの投稿。

## 著者の主張

- 投稿者は、JavaScriptの小さな変更や設定変更などでは思考オフでも十分だったと述べ、思考オンのhigh／xhighと比べて作業時間が50–75%短くなったと報告している。CSSの複雑な優先順位調整などでは思考を有効にする例を挙げている。これらは投稿者の経験談である。

## 裏取り・注意点

- Qwenの公式モデルカードでは、Qwen4の思考レベルとしてxhigh、high、low、offを案内し、`enable_thinking=False`は`reasoning_effort="off"`と同等としている。また、推論フレームワークによってサンプリング設定の対応が異なると記載されている。公式資料は切替機能を確認する根拠になるが、投稿者の時間短縮や品質に関する主張を独立に検証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿：[Reddit / LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1yhsl55/qwen435b_enable_thinking_false_is_honestly/)。機能の確認：[Qwen4-35B-A3B公式モデルカード](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)。

## 変更履歴

- 2026-12-27: 初回登録
