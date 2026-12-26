---
name: "You.com Web Search API"
genre: "link-service"
url: "https://you.com/"
pricing: "freemium"
pricing_detail: "Web Search APIは$5/1,000 calls。公式料金ページには無料で1日100 queriesの枠と$100 free creditの案内がある。Billing文書では新規アカウントに登録時$10、確認後に追加$90、クレジット有効期限は付与後90日。"
signup_required: true
flags: ["unverified"]
risk_notes: "投稿では$100クレジットを一括で案内しているが、公式Billing文書では新規アカウントに登録時$10、アカウント確認後に追加$90と記載。クレジットは付与から90日で失効する。"
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ONANIDEVIL/status/2136619542185189582"]
fetched_at: "2026-12-26T04:21:07Z"
---

# You.com Web Search API

## 目的

- AIエージェントやRAG、検索UIなどにWeb検索結果を渡すWeb Search API。

## 何ができるか

- Webとニュースの検索結果を1回の呼び出しで取得でき、1 callあたり最大100件。スニペットやハイライト、条件に応じてページ本文を扱える。これは公式資料に記載された機能であり、個別用途での品質や効果はここでは実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式料金ページではWeb Search APIが$5/1,000 calls、無料枠が1日100 queriesと案内されている。公式Billing文書では新規アカウントの無料APIクレジットは登録時$10、アカウント確認後に追加$90で、付与から90日で失効する。投稿の「$100（約2万回分）」は$5/1,000 callsの単価で割った概算。

## 登録の要否

- アカウントのクレジットを利用する通常のAPI利用では、登録とAPIキーが必要。公式QuickstartにAPIキー取得手順がある。カード不要との記載は無料クレジット利用について確認できる。公式Billing文書にはキー・アカウントなしのmachine payments経路も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
