---
name: "Qwen-Image-Edit-2511でソフィア全域のアイソメトリック地図を作る手順"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yo674i/i_finetuned_qwenimageedit2511_to_draw_the_whole/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "投稿者の説明に基づく手順で、独立した実用性・再現性の確認はない。LoRAの学習設定やデータセット規模など、再現に必要な詳細は記事に記載されていない。約14,000タイル、RTX 5090 2台、約15秒/タイルという数値も投稿者の報告。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134999711568236995"]
fetched_at: "2026-12-21T23:00:51.999603+00:00"
---

# Qwen-Image-Edit-2511でソフィア全域のアイソメトリック地図を作る手順

## テーマ

- Qwen-Image-Edit-2511をLoRAで調整し、ブルガリアのソフィア全域をアイソメトリックなタイル画像として描く制作手順。

## 著者の主張

- 投稿者は、3Dで街をアイソメトリックグリッド上に描画してタイルに分割し、ChatGPTで作った描画例を使ってQwen-Image-Edit-2511のLoRAを学習したと説明している。生成時に畑が村に変わる問題には、草地・畑の例を追加して再学習し、問題のあるタイルを別seedで再生成したという。最後に描画を対応する3Dレンダーへ位置合わせし、タイル間の継ぎ目をブレンドした。投稿者の報告では、Vast.aiで借りたRTX 5090を2台使い、約14,000タイルを約15秒/タイルで処理した。

## 裏取り・注意点

- 投稿本文に具体的な工程があるため、記事自体を手順の出典として掲載。Qwen公式のモデルカードにはQwen-Image-Edit-2511のDiffusers利用例とLoRA対応の説明があるが、この投稿者の学習・タイル処理手順を独立に検証するものではない。学習設定、データセット規模、タイル寸法、後処理の具体的な方法は記事に記載されておらず、再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者の投稿: https://www.reddit.com/r/StableDiffusion/comments/1yo674i/i_finetuned_qwenimageedit2511_to_draw_the_whole/
Qwen公式モデルカード: https://huggingface.co/Qwen/Qwen-Image-Edit-2511

## 変更履歴

- 2026-12-22: 初回登録
