---
name: "Multi Character Lora (Moss)"
genre: "image-gen"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yonlna/multi_character_lora_moss/"
published: "2026-12-19"
author: "u/Asaghon"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2134497894438957490"]
fetched_at: "2026-12-21T10:07:05.327174+00:00"
---

# Multi Character Lora (Moss)

## テーマ

- MOSS-Imageで複数のキャラクターLoRAを使う際、配置と適用範囲を矩形で指定するワークフロー。作者は、矩形を描いてノードからプロンプトに境界ボックスを追加し、生成が数ステップ進んだ段階で画像を走査して人物の輪郭に合わせてマスクを補正する方法を紹介している。人物が重なる場合は前面に置く人物の優先順位を指定し、単純な構図では走査を無効にして矩形だけを使用できるという。

## 著者の主張

- 作者はClaudeを利用してノードを作成し、MOSS-Imageで試したと述べている。RTX 4070（VRAM 12GB、RAM 32GB）で約400万画素の生成に1分44秒かかったと報告。複雑な構図でのマスク走査は完全ではないものの、顔の領域は多くの場合適切に見えたとしている。Krea 2への対応についても返信で作業状況を報告している。

## 裏取り・注意点

- unverified。記事に記載された手順と作者の報告を確認した。実用性・再現性・生成時間は独立に確認していない。投稿時点ではGitHub公開を検討中で、対象ノードの配布先や導入手順は本文から確認できない。Krea 2対応は作者の返信による報告であり、公開版の対応状況は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Reddit：Multi Character Lora (Moss)](https://www.reddit.com/r/StableDiffusion/comments/1yonlna/multi_character_lora_moss/) — 作者による手順、作例、使用したLoRAへのリンク。 [Reddit投稿データ](https://www.reddit.com/r/StableDiffusion/comments/1yonlna/multi_character_lora_moss/.json) — 公開日時の確認。

## 変更履歴

- 2026-12-22: 初回登録
