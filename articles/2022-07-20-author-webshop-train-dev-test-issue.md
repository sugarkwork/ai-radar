---
name: "WebShopのtrain/dev/test分割に関するIssue"
genre: "article"
url: "https://github.com/princeton-nlp/WebShop/issues/1"
published: "2022-07-20"
flags: ["unverified"]
risk_notes: "Issue内の説明では、テキスト環境のtestは先頭500件、evalは500〜1499件、trainは1500件目以降。一方、後日のコメントはtrain_search_il.pyのtrain範囲が500件目以降としている点を疑問視している。スクリプト間で分割定義が異なる可能性があり、利用時は対象コードと版を照合すること。分割データそのものの配布はこのIssueで確認できない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2138266198903279884"]
fetched_at: "2026-12-31T10:50:35.820347+00:00"
---

# WebShopのtrain/dev/test分割に関するIssue

## テーマ

- WebShopのtrain/dev/test分割の範囲と、テスト結果を比較可能にするための分割情報に関するIssue。

## 著者の主張

- 回答者は、テキスト環境でgoalsを読み込みshuffleした後、先頭500件をtest、次の1000件をeval、残りをtrainとして使うと説明している。また別コメントにはtrain_search_il.pyのtrain範囲が500件目以降と記され、この違いへの疑問が示されている。

## 裏取り・注意点

- Issue本文で分割範囲の説明とコード上の範囲が確認できる。公式READMEはWebShopの環境・実行条件を説明するが、このIssueの分割範囲について独立した検証や分割データの配布は確認できない。Issue記載の説明として扱い、実利用時は対象コードの版と分割定義を照合すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [WebShop Issue #1](https://github.com/princeton-nlp/WebShop/issues/1)（投稿日 2022-07-20、回答・コメント 2022-07-23、2022-08-30）。[公式WebShop README](https://github.com/princeton-nlp/WebShop)

## 変更履歴

- 2026-12-31: 初回登録
