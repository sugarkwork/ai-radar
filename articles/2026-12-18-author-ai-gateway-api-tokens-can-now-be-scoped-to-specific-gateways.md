---
name: "AI Gateway API tokens can now be scoped to specific gateways"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-12-18-gateway-scoped-tokens/"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/CFchangelog/status/2134348214526746824"]
fetched_at: "2026-12-21T17:45:01.675709+00:00"
---

# AI Gateway API tokens can now be scoped to specific gateways

## テーマ

- Cloudflare AI GatewayのAPIトークンを、指定したゲートウェイに限定する設定。

## 著者の主張

- 記事は、アカウント所有のAPIトークンで「Specified AI Gateways」スコープを選ぶか、各ゲートウェイのSettingsから「Create token for this gateway」を選んで作成できると説明する。権限はIndividual AI Gateway Run（推論実行）、Read（ゲートウェイの表示、ログとプロバイダーキーを含む）、Write（表示・編集・削除、ログとプロバイダーキーを含む）。権限は相互に重ならず、推論と管理の両方にはRunとWriteが必要とされる。

## 裏取り・注意点

- 上記の手順・権限・対応エンドポイントはCloudflareの公式変更記事に記載された内容。記事によればトークンはゲートウェイのinternal_idを指定し、そのIDは再利用されない。REST API（/ai/run、/ai/v1/*）でAI Gateway Runトークンを使う場合はcf-aig-gateway-idヘッダーでゲートウェイを指定する必要があり、指定しないリクエストにはWorkers AI権限が必要とされる。ここでは実機での動作を独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式変更記事（公開日: 2026-12-18）。https://developers.cloudflare.com/changelog/post/2026-12-18-gateway-scoped-tokens/

## 変更履歴

- 2026-12-22: 初回登録
