---
name: "OpenLingo"
genre: "other"
url: "https://github.com/pretzelai/openlingo"
flags: ["unverified"]
risk_notes: "子ども向け版としての機能・適性はREADMEで確認できません。投稿者が述べた「子ども版」は提案であり、既存機能としては確認できません。"
repo: "pretzelai/openlingo"
stars: 391
forks: 69
open_issues: 6
size_kb: 22357
language: "TypeScript"
created: "2026-02-10"
updated: "2026-05-27"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136759423582237002"]
fetched_at: "2026-12-26T10:48:07.380834+00:00"
---

# OpenLingo

## 出来ること

- READMEによると、選択したLLMを使う会話練習、対話型演習、SM-2方式の間隔反復カード、学習ユニット生成、記事の段落ごとの翻訳を提供します。演習には翻訳、穴埋め、リスニング、発話練習などが含まれ、音声機能にはOpenAIのTTSとWhisperを使うと記載されています。

## 目的・背景

- AIチューターとの会話や演習を通じて言語を学ぶプラットフォームとしてREADMEで紹介されています。子ども向けに設計されたことや、子ども向け版が実装済みであることは確認できません。

## 依存関係

- README記載の構成はNext.js 16、React 19、PostgreSQL 16、Drizzle ORM、Vercel AI SDK 6、Bunです。TTS/STTにOpenAI、音声キャッシュにCloudflare R2を使用すると記載されています。

## 実行条件

- READMEではBun、PostgreSQL用Docker、OpenAI・Anthropic・GoogleのいずれかのAIプロバイダーAPIキーを前提条件として挙げています。

対応言語: READMEはドイツ語、フランス語、スペイン語、イタリア語、ポルトガル語、ロシア語、アラビア語、ヒンディー語、韓国語、中国語（Mandarin）、日本語、英語を対応言語として列挙しています。各言語に頻度辞書とCEFR分類があると記載。（出典: https://github.com/pretzelai/openlingo）
日本語対応: 日本語は対応言語として記載され、ひらがな・カタカナ・漢字を含む。頻度辞書とCEFR分類も記載されています。（出典: https://github.com/pretzelai/openlingo）

## 最短手順

- READMEの手順は、リポジトリをcloneして`bun install`、`example.env.local`を`.env.local`へコピーしてAPIキーを設定、`bun run db:up`・`bun run db:migrate`・`bun run db:seed`を実行し、最後に`bun run dev`で起動する流れです。

## 変更履歴

- 2026-12-26: 初回登録
