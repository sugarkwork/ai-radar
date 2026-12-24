---
name: "Fixing shiny skin in MiniMax H3 close-ups: one LoRA and a lighting rewrite (same seed)"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1ynedxw/fixing_shiny_skin_in_minimax_h3_closeups_one_lora/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "投稿者の比較は1キャラクター・2シードに限られ、LoRAと照明プロンプトを同時に変更しているため、各変更の効果を分離して確認した結果ではない。投稿者はLoRAで暗く・寒色寄りになり、額に光沢が残るとも報告している。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133825436119687324"]
fetched_at: "2026-12-24T08:33:35.834900+00:00"
---

# Fixing shiny skin in MiniMax H3 close-ups: one LoRA and a lighting rewrite (same seed)

## テーマ

- MiniMax H3のクローズアップで肌の強い光沢を抑えるための、LoRA設定と照明プロンプトの変更例。

## 著者の主張

- 投稿者は、MiniMax-H3-Facial-Realism-CloseUpを強度1.0で適用し、トリガー語「Facial Realism:」をプロンプト冒頭に置いたうえで、照明を「broad, diffused, low-contrast light from a large soft source near the camera」、肌を「soft, matte, evenly powdered skin」と指定したと説明している。投稿者の観察では、照明変更で頬の強い反射が弱まり、LoRAでアップスケール後に見えた黒い斑点や粗い毛穴が減った。一方、目の色指定「Amber eyes」は橙色に発色し、「Dark brown eyes」では通常に見えたという。

## 裏取り・注意点

- 記事本文で確認できる比較条件は、同じモデル・シード・初期フレームを使い、右側にLoRAと照明・肌のプロンプト変更を加えたもの。投稿者自身が1キャラクター・2シードのみと明記しているため、効果の一般化や各変更の寄与は未確認。LoRA配布元のモデルカードには推奨チェックポイント1800または2000、Rank 16、トリガー語「Facial Realism」の記載がある。記事中の結果は投稿者の報告であり、独立した検証結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://www.reddit.com/r/StableDiffusion/comments/1ynedxw/fixing_shiny_skin_in_minimax_h3_closeups_one_lora/
LoRA配布元モデルカード: https://huggingface.co/prithivMLmods/MiniMax-H3-Facial-Realism-CloseUp

## 変更履歴

- 2026-12-24: 初回登録
