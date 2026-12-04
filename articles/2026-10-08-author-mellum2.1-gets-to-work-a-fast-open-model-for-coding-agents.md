---
name: "Mellum2.1 Gets to Work: A Fast Open Model for Coding Agents"
genre: "article"
url: "https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/"
published: "2026-10-08"
flags: ["unverified"]
risk_notes: "記事は評価結果の図を掲載していますが、本文だけでは評価スコアや再現に必要な全条件を確認できません。投稿者のRTX 3080上の速度・PA Coreスコアは投稿者による報告で、独立検証は確認できていません。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/PaulGug/status/2126413252704010671"]
fetched_at: "2026-11-28T14:33:17.046887+00:00"
---

# Mellum2.1 Gets to Work: A Fast Open Model for Coding Agents

## テーマ

- JetBrainsによるMellum2.1の紹介記事。12BのMixture-of-Expertsモデルで、2.5Bのactive parametersを持ち、coding agentやsub-agent、ローカルまたは自前インフラでの利用を想定すると説明している。記事では、強化学習を中心とするpost-training、複数モデルとの評価比較、速度、利用例を紹介。

## 著者の主張

- JetBrainsは、Mellum2.1がコードベースを探索し、ファイルを編集し、変更を確認する能力を持つと説明している。また、Mellum2やQwen3.5-9B、Gemma 4 E4Bと同一の評価設定で比較し、agentic codingを含む複数領域で改善したと述べる。速度については、重い負荷で比較対象中もっとも速く、単一リクエストではMTPにより約1.6倍速いとしている。これらは記事著者による報告。

## 裏取り・注意点

- 記事本文で確認できる仕様と利用条件は、12B MoE・2.5B active parameters、Apache 2.0ライセンス、Hugging Faceでの配布、およびローカル・自前インフラでの利用。公式モデル配布ページにはGGUF量子化版とllama.cpp等での起動例がある。公式記事の比較評価や速度の主張は記事に記載された結果であり、RTX 3080上の速度やPA Coreスコアは別の投稿者による報告として区別する。記事掲載の図表の詳細条件や投稿者の測定を独立に再現した結果は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- JetBrains公式記事: https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/ ／ JetBrains公式GGUF配布ページ: https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF

## 変更履歴

- 2026-12-04: 初回登録
