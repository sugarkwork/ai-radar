---
name: "An updated Clairic and Clairic-flash are now open-weight, from the new Workers AI Superintelligence team"
genre: "article"
url: "https://blog.cloudflare.com/open-clairic/"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "性能比較はCloudflareの内部評価で、独立評価は未確認。Clairicのモデル個別ページには入力100万トークン当たり$0.10と記載され、料金表の$0.24と相違する。料金は2026-12-23更新の公式料金表を参照。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123378162906357903"]
fetched_at: "2026-12-25T02:45:52.097211+00:00"
---

# An updated Clairic and Clairic-flash are now open-weight, from the new Workers AI Superintelligence team

## テーマ

- Cloudflareが文書から型付きの値を抽出するClairicの更新版と軽量版Clairic-flashを発表。Workers AIでの利用とHugging Faceでの重み公開を紹介する。

## 著者の主張

- Alex Reneau、Michelle Chen、Kevin Flansburgは、各フィールドを並列に自己回帰生成する構成への変更で抽出精度が改善したと報告。画像・PDFからの抽出、表の行単位での取得、信頼度や文字位置の返却を説明している。内部評価の新規テキスト336フィールドではClairicが335、flashが328を正解と報告。自己ホスト環境での同評価のHTTP応答中央値はそれぞれ358ms、155msだった。

## 裏取り・注意点

- 記事は内部評価を方向性の参考と明記。画像・PDFの上限は記事では合計4ページ・画像だが、flashの公式モデル文書では合計32、画像またはPDFごとに4 MiB、リクエスト全体16 MiBと記載されている。利用時は対象モデルのAPI文書を確認すること。公式料金表ではClairicは入力100万トークン当たり$0.24、flashは$0.10。Workers AIには日次10,000 Neuronsの無料割当があり、超過利用にはWorkers Paidが必要。記事の割引は2026-12-01終了予定の期間限定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式記事 https://blog.cloudflare.com/open-clairic/ 、公式料金表 https://developers.cloudflare.com/workers-ai/platform/pricing/ 、API文書 https://developers.cloudflare.com/workers-ai/models/clairic-flash/ および https://developers.cloudflare.com/workers-ai/models/clairic/

## 変更履歴

- 2026-12-25: 初回登録
