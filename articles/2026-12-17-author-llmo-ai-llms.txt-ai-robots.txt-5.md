---
name: "LLMO 対策・AI検索 対策を自社サイトのコードで｜llms.txt、AI のクローラーを許可する robots.txt、構造化データ、5万件を超えたサイトマップの分け方"
genre: "article"
url: "https://exbridge.jp/vibeblog/2026-12-17-llmo-taisaku-llms-txt-robots-txt-kouzouka-data.html"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/xb_bittensor/status/2133469931043991616"]
fetched_at: "2026-12-25T07:06:03.655591+00:00"
---

# LLMO 対策・AI検索 対策を自社サイトのコードで｜llms.txt、AI のクローラーを許可する robots.txt、構造化データ、5万件を超えたサイトマップの分け方

## テーマ

- 株式会社エクスブリッジの小嶋 篤氏が、自社サイトでの SEO・AEO・GEO（LLMO）対応を PHP の実装例とともに解説。robots.txt の User-agent 別設定、DB からの llms.txt 動的生成、FAQ と JSON-LD の同一データ源からの生成、サイトマップの分割、サーバー側でのクローラー記録を扱う。

## 著者の主張

- 著者は検索インデックスへの登録を土台に対策を進める方針を示す。robots.txt では名前付きの節にも管理画面等の Disallow を記載し、学習用 GPTBot と検索用 OAI-SearchBot を個別に制御できると説明する。llms.txt は公開中の本の DB 情報から生成し、FAQ は HTML と JSON-LD で共有する。自社では 51,090 URL になったため、45,000 件を超えた段階でサイトマップ索引に切り替え、各ファイルを 25,000 件ずつに分割したと報告する。クローラーの訪問はサーバーログで記録し、引用状況とは分けて確認する方法を紹介している。

## 裏取り・注意点

- 一次資料でコード例と手順の掲載を確認。実装の動作および実用・再現性は未確認（unverified）。llms.txt は提案仕様であり、AI 事業者による利用や検索での引用増加は保証されないと著者自身も説明している。51,090 件は著者の報告値。記事の診断点はタグ等の数え上げによる目安で、実際の AI 検索順位の測定値ではない。User-Agent は偽装可能なため、厳密な確認には各社公開の IP 範囲との照合が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 株式会社エクスブリッジ、小嶋 篤（BittensorMan）、2026年12月17日公開。https://exbridge.jp/vibeblog/2026-12-17-llmo-taisaku-llms-txt-robots-txt-kouzouka-data.html

## 変更履歴

- 2026-12-25: 初回登録
