---
name: "Shop MCPでエージェントに商品検索・カート・チェックアウトを追加する"
genre: "article"
url: "https://shopify.dev/docs/agents/shop-mcp"
published: "2026-10-13"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2131741629706891556"]
fetched_at: "2026-12-27T11:14:40.232942+00:00"
---

# Shop MCPでエージェントに商品検索・カート・チェックアウトを追加する

## テーマ

- Shop MCPをMCPクライアントやアプリから利用し、Shopify加盟店の商品検索から購入までをエージェントに組み込む方法。

## 著者の主張

- Shopifyは、Shop MCPを商品検索、カート作成、チェックアウト、注文追跡に使えるホスト型MCPサーバーとして案内している。Shopへのサインインなしでも検索・店舗検索・カート・チェックアウトを利用でき、サインイン後はShop Payや保存済み情報、注文追跡などを利用できる。Shopifyはこれらの機能を公式資料で説明している。

## 裏取り・注意点

- 公式資料にある接続先は https://mcp.shop.com/（末尾に /mcp を付けない）。資料の手順例はShop CLIをインストールし、`shop skill --install`、続けて `shop search 'rain jacket' --country CA --currency CAD --limit 5` を実行するもの。MCPクライアントはMCP仕様の `2026-07-28` 版に対応する必要があり、未対応ならShop CLIまたはHTTPを使うよう案内されている。検索にはアカウントやAPIキーが不要。購入完了時のエージェント操作には購入者の確認が必要とされる。これは公式資料に記載された仕様と手順であり、この候補の環境での実動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Shopify公式ドキュメント「About Shop MCP」: https://shopify.dev/docs/agents/shop-mcp

## 変更履歴

- 2026-12-27: 初回登録
