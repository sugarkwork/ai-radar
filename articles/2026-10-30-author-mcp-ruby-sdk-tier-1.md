---
name: "公式MCP Ruby SDKがTier 1に到達"
genre: "article"
url: "https://blog.modelcontextprotocol.io/posts/ruby-sdk-tier-1/"
published: "2026-10-30"
flags: ["unverified"]
risk_notes: "適合性やTier 1要件の達成は公式ブログおよび評価資料の記載に基づく。個別環境での実機動作や独立した再測定は確認していない。記事は非実装のlegacy SSE transportを挙げる一方、Ruby SDK READMEはStreamable HTTP（including SSE）をサポートすると記載しており、両者は別のSSE対応を指す。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/nagasawatsubasa/status/2119571025147101588"]
fetched_at: "2026-12-04T11:34:18.113249+00:00"
---

# 公式MCP Ruby SDKがTier 1に到達

## テーマ

- Model Context Protocolの公式Ruby SDKが、SDK tiering systemのTier 1に到達したという公式ブログ記事。

## 著者の主張

- 記事によると、mcp gem 1.2.0以降はMCP仕様2026-07-28をサポートし、2025-11-25と2026-07-28の採点対象となるクライアント・サーバー適合シナリオで100%を達成したとする。stateless lifecycle、multi round-trip requests、cache hintsなどの実装内容と、SDKの導入・更新手順も紹介している。

## 裏取り・注意点

- 公式SDKリポジトリのREADMEはRuby SDKがMCPサーバーとクライアントを構築でき、stdioとStreamable HTTP（SSEを含む）を扱うと説明している。記事が非実装とするlegacy SSE transportとは区別が必要。Tier 1評価Issueには、適合性スコアや評価条件が記載されている。これらは公式資料の記載であり、個別環境での動作を独立に実測した結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式記事、公式Ruby SDK README、公式Tier 1評価Issueを参照。

## 変更履歴

- 2026-12-04: 初回登録
