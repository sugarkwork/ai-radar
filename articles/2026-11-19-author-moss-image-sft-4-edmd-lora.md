---
name: "MOSS-Image SFTを4ステップで使うeDMD蒸留LoRAの手順と評価"
genre: "article"
url: "https://comfyui-wiki.com/en/news/2026-11-19-moss-4step-edmd-lora"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "生成速度・画質・文字描画の数値は記事および配布者が述べた測定結果で、独立した包括的検証ではない。記事は限定的なユーザー比較にも触れるが、その条件や再現性はここでは確認できていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123682843134169215"]
fetched_at: "2026-12-25T16:42:02.689065+00:00"
---

# MOSS-Image SFTを4ステップで使うeDMD蒸留LoRAの手順と評価

## テーマ

- MOSS-Image SFT用の4ステップLoRAをComfyUIで使う手順と、作者が示す評価結果・制約をまとめた記事。

## 著者の主張

- 記事は、LoRAをstrength 1.0、4 steps、CFG 1で使い、50ステップ版のlayer-skipping設定やnegative prompt設定は加えないよう案内している。ComfyUI用LoRAファイルと、ベースモデル・テキストエンコーダー・VAEの配置先も記載。記事によれば、22枚の1024×1024画像の処理時間はComfy Cloudの課金GPU時間で26.6秒（50ステップ版は387.3秒）、fine texture平均は教師モデル比1.22倍、文字描画テストは15件中14件で指定文字列が正しかった。これらは記事が配布者自身の測定値として紹介している。記事は水彩などの柔らかい描画や密な写真ディテールで教師モデルを下回る例、写実的な顔の弱さや四肢欠落の報告にも触れている。

## 裏取り・注意点

- 記事自体に具体的な設定値とファイル配置があり、記載された手順の出典として採用。リンク先の配布者ページでも4ステップ、CFG 1、ComfyUI向けファイルの存在と作者測定の記載を確認した。数値や効果は作者側の報告として扱い、独立実測とは区別する。実用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事（ComfyUI Wiki）](https://comfyui-wiki.com/en/news/2026-11-19-moss-4step-edmd-lora)
[配布者のモデルカード（Hugging Face）](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA)

## 変更履歴

- 2026-12-25: 初回登録
