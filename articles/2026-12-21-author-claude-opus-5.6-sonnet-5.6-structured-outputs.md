---
name: "Claude Opus 5.6／Sonnet 5.6のStructured Outputs変更"
genre: "article"
url: "https://claude.com/changelog/structured-outputs-v2"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2135170122818191560"]
fetched_at: "2026-12-22T10:37:52.311817+00:00"
---

# Claude Opus 5.6／Sonnet 5.6のStructured Outputs変更

## テーマ

- Claude Opus 5.6とClaude Sonnet 5.6におけるStructured Outputs v2への変更と、スキーマに一致しない出力が起きた場合の扱い。

## 著者の主張

- Anthropicは、両モデルではJSON出力とstrict tool useのどちらもスキーマ一致が保証されないと説明している。応答がスキーマに一致できない場合、Claude APIでは停止理由`schema_enforcement_failed`が返り、Amazon Bedrockでは当面400エラーになるため、アプリは両方を処理する必要があるとしている。

## 裏取り・注意点

- Anthropic公式Changelog本文で変更点と停止理由、Bedrock側の400エラーを確認。これは公式資料に基づく変更案内であり、記載された挙動を独立に実行検証したものではない。記事内のコード画像は本文として確認できていないため、具体的なコード手順は転記していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式Changelog「Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6」

## 変更履歴

- 2026-12-22: 初回登録
