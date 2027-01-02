---
name: "Apache Airflow SAML認証で公開URLと内部リクエストURLが食い違う問題"
genre: "article"
url: "https://github.com/apache/airflow/issues/77365"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "問題の発生状況と修正案は投稿者による報告・提案であり、issue本文では再現や修正の独立検証を確認できない。unverified。実用性・再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/samtagon38824/status/2126532972732153865"]
fetched_at: "2027-01-02T05:12:20.638423+00:00"
---

# Apache Airflow SAML認証で公開URLと内部リクエストURLが食い違う問題

## テーマ

- Apache AirflowのAWS Auth Managerで、TLS終端プロキシやロードバランサーの背後に置いた場合にSAML認証のACS URL検証が失敗するという報告。

## 著者の主張

- 投稿者は、内部FastAPIサーバーへのリクエストがHTTP・内部ポートで届く一方、`airflow.cfg` の `base_url` は公開HTTPS URLである構成を説明している。`_prepare_request()` が `request.url.scheme` と `request.url.port` を使うため、python3-samlが再構成するURLとIdPのSAML `Destination` が食い違い、認証が中断すると報告。修正案は、`base_url` のschemeとportを反映し、明示portがなければHTTPSは443、HTTPは80を使い、それもなければリクエストportに戻すこと。これらは投稿者の説明・提案であり独立確認ではない。

## 裏取り・注意点

- issue本文には対象コードの抜粋、構成例、想定されるURL不一致、修正案がある。投稿者はApache Airflow main（Airflow 3.0+）とAmazon providerを記載。issue上で再現結果や修正済みの証拠は確認できず、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Apache Airflow公式リポジトリのissue本文。https://github.com/apache/airflow/issues/77365

## 変更履歴

- 2027-01-02: 初回登録
