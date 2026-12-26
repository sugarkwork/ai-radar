---
name: "Japan’s informatics institute opens AI model and its data after earlier version called itself ChatGPT"
genre: "article"
url: "https://casrai.org/news/llm-jp-4-2-chatgpt-identity-training-data-2026"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "評価値は記事が説明する専用ベンチマーク上の結果で、LLM-jp-4.2プレビュー版の値。実運用全般での効果を示すものではなく、誘導的な質問への誤答も残ると記事とNIIが述べている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/chleya243425/status/2136653187989881321"]
fetched_at: "2026-12-26T03:47:12.581330+00:00"
---

# Japan’s informatics institute opens AI model and its data after earlier version called itself ChatGPT

## テーマ

- 合成された学習データに含まれる生成元モデルの自己言及が、学習先モデルの自己同定に混入する問題と、そのデータを文脈に応じて処理した事例。

## 著者の主張

- CASRAI記事は、LLM-jp-4のSFT例の多くがgpt-oss-120bで生成され、そのモデルが推論過程でChatGPTやOpenAIを名乗る傾向があったため、LLM-jp-4にも誤った自己同定が現れたと説明する。一律の名称置換ではOpenAIに関する正しい記述まで書き換わり、逆方向の誤りが増えた。LLM-jp-4.2ではQwen3.8-27Bで言及箇所を前後の文脈から分類し、自己や開発元を指す場合は置換、事実や引用中の言及は維持、判断が難しい例は除外する方式に変更した、と記事は述べる。記事が紹介するプレビュー版の評価では、LLM-jp-4.2の最終回答におけるO→L誤りは3.9%、L→O誤りは0.1%。NII公式記事も、文脈分類、置換・維持・除外の処理、および同じプレビュー値を記載している。

## 裏取り・注意点

- NIIの公式技術記事で、モデルベースの文脈フィルタにQwen3.8-27Bを使用したこと、約2,039万件中441,157件を置換し40,248件を除外したこと、専用ベンチマークのプレビュー版評価値を確認した。記事の評価は426問に各8回答を生成し、GPT-5.4で出典付き事実と照合したものとNIIは説明する。最終回答の数値はLLM-jp-4.2プレビュー版に関するもので、実運用での包括的な改善を独立に実測した結果ではない。誘導的な問いには誤答しやすい傾向が残るとNII公式記事も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（CASRAI、2026-12-25）: https://casrai.org/news/llm-jp-4-2-chatgpt-identity-training-data-2026
NII公式技術記事「LLM-jp-4.2 モデルの公開」: https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/

## 変更履歴

- 2026-12-26: 初回登録
