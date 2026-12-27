---
name: "IsEvenAI"
genre: "coding-agent"
url: "https://github.com/chayuto/is_even_ai"
repo: "chayuto/is_even_ai"
license: "MIT"
stars: 0
language: "Ruby"
created: "2026-11-22"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 66
archived: false
flags: ["unverified"]
risk_notes: "README has a deliberate parody tone and makes production-grade framing claims; treat its descriptions as author-provided. The supplied README ends partway through the Providers examples, so later documentation and conditions could not be reviewed. No independent runtime verification was performed."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124858162150809692"]
fetched_at: "2026-12-27T13:32:26.178629+00:00"
---

# IsEvenAI

## 出来ること

- Rubyから整数の偶奇判定をAIプロバイダーに依頼するgem。READMEではJev、OpenAI、Anthropic Claude、Google Gemini、OpenAI互換エンドポイントを挙げ、確信度しきい値、キャッシュ、不確実時のフォールバックやコールバックの設定例を示しています。READMEはパロディ兼教育プロジェクトと説明し、通常の `Integer#even?` は高速・無料・オフラインで正しいため使い続けるよう案内しています。

## 目的・背景

- 偶奇判定にAIを使うという冗談を通じ、確率的な判定、確信度ゲート、フォールバックなどを扱うパロディ兼教育用プロジェクト。

## 依存関係

- READMEによると実行時依存関係はなく、HTTP通信にはRuby標準の `Net::HTTP` を使用します。

## 実行条件

- README記載の要件はRuby 3.2以降。プロバイダー呼び出しには対応する環境変数のAPIキーが必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gemfileに `gem "is_even_ai"` を追加して `bundle install` し、`require "is_even_ai"` を記述します。`IsEvenAI.configure` でproviderやcacheなどを設定し、例では `IsEvenAI.even?(42)` を呼び出します。利用するプロバイダーのAPIキーはREADME記載の環境変数に設定します。

## 変更履歴

- 2026-12-27: 初回登録
