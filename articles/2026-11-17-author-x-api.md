---
name: "X API：トレンド取得レスポンスの地点情報"
genre: "article"
url: "https://docs.x.com/changelog#nov-17-2026"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "元投稿は11/18 8:34公開と記載しているが、公式変更履歴の該当項目は2026-11-17と表示されている。時刻とタイムゾーンは確認できない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/yabetchi_iPhone/status/2122893965758517551"]
fetched_at: "2026-12-23T12:51:59.255753+00:00"
---

# X API：トレンド取得レスポンスの地点情報

## テーマ

- X API v2のトレンド取得で返される地点情報と、v1.1からの移行方法。

## 著者の主張

- X公式変更履歴によると、GET /2/trends/by/woeid/:woeid のレスポンスに meta.location が既定で含まれる。woeid と name を返し、判明している場合は country、country_code、place_type、parent_id も返す。

## 裏取り・注意点

- 公式変更履歴では全対応バージョンで追加パラメーターは不要と説明されている。v1.1 GET trends/place の locations 配列にあった name と woeid は、v2では meta.location から取得する。APIへの実リクエストは行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- X API changelog and release notes、Nov 17, 2026「Trends by WOEID: location in the response」 https://docs.x.com/changelog#nov-17-2026

## 変更履歴

- 2026-12-23: 初回登録
