---
name: "Qwen4とMuse Glimmer 1.5のオランダ語品質・量子化比較"
genre: "eval"
url: "https://www.reddit.com/r/LocalLLM/comments/1ytfmgc/qwen4_vs_muse_glimmer_15_dutch_language_quality/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "結果は投稿者による単一タスクの実用比較で、統制されたベンチマークではない。歴史的事実や参照サイトの利用状況は投稿者自身も独立検証していない。記載された速度・品質差はこの構成と課題での報告であり、他の環境やタスクでの再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136658863407477180"]
fetched_at: "2026-12-26T22:20:30.763959+00:00"
---

# Qwen4とMuse Glimmer 1.5のオランダ語品質・量子化比較

## テーマ

- 実務に近いオランダ語の歴史調査・長文記事作成タスクで、Qwen4-35B-A3BのLoRA構成とMuse Glimmer 1.5 30Bの量子化構成を比較した投稿者の記録。

## 著者の主張

- 投稿者は、ベルギーのアールスト・カーニバルについて、ウェブサイトを調べて歴史情報を確認し、出典一覧付きで1,000語以上のオランダ語記事を書く課題を実施したと述べている。Qwen4ではMultilingual-Fix LoRA、EuroPolyglot LoRA、LoRAなしを比較し、自身の試行ではLoRAなしの方が自然なオランダ語だったと報告。Muse Glimmer 1.5ではUD-Q4_K_XLが約10 tokens/s、UD-IQ3_Mが38.8 tokens/sで、記事長はそれぞれ2,387語と2,113語、出典数は8件と12件だったという。投稿者はこの試行でIQ3_Mに明白なオランダ語品質低下を感じなかった一方、どちらのモデルにも誤りがあったとしている。

## 裏取り・注意点

- 記事本文には、投稿者のPC構成（RTX 5060 Ti 16GB、Ryzen 7 3700X、RAM 64GB、Windows 11、Unsloth Desktop）と量子化・速度の比較表がある。これらの性能値や品質評価は投稿者の報告であり、独立測定ではない。投稿者自身が、科学的に統制されたベンチマークではなく、歴史的主張や報告されたウェブサイト訪問もすべて独立検証していないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿本文（2026-12-25公開）。

## 変更履歴

- 2026-12-26: 初回登録
