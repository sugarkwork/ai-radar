---
name: "fuckAIGC"
genre: "prompt-other"
url: "https://github.com/mengxizhuo/fuckAIGC"
repo: "mengxizhuo/fuckAIGC"
license: "MIT"
stars: 140
language: "unknown"
created: "2026-12-21"
updated: "2026-12-21"
forks: 24
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 15
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された知網の検出結果と手法の効果は作者による報告で、独立に確認されていません。提示された入力にはREADMEのみが含まれ、参照されているprompt.md本文も確認できていないため、プロンプト全文と実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135280526437290389"]
fetched_at: "2026-12-22T08:03:10.489492+00:00"
---

# fuckAIGC

## 出来ること

- READMEは、知網（CNKI）のAIGC検出を意識した文章改稿向けプロンプトの方針として、原文の文構造を保ちながら表現を変え、表や短い遷移文も処理対象にする方法を説明しています。検出率の数値はREADMEに記載された作者の報告です。

## 目的・背景

- READMEの説明では、自由な学術調の書き換えや、表・短い説明文を改稿から漏らすことが検出結果に影響しうるとしています。これはREADMEに記載された作者の説明であり、独立に検証した結論ではありません。

## 依存関係

- READMEはClaude、DeepSeek、GPT、Geminiなどの大規模言語モデルにプロンプトを投入する方法を例示しています。特定のモデルや実行環境が必須とは記載されていません。

## 実行条件

- READMEは、prompt.mdから提示詞本文をコピーし、System Promptまたは新しい対話の最初の指示として投入する手順を示しています。小節ごとに500～1200字を目安に処理し、数字・略語・固有名詞・引用番号・図表番号を人手で確認するよう記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのprompt.mdを開き、提示詞本文をコピーする。2. 大規模言語モデルのSystem Promptまたは新しい対話の最初の指示として投入し、本文を小節ごとに500～1200字程度で処理する。3. 文字による要約表や短い遷移文も必要に応じて同じ手順で扱い、数字・略語・固有名詞・引用番号・図表番号を人手で照合する。READMEに記載された結果は作者報告で、実用性と再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
