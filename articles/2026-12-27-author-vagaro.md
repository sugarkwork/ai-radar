---
name: "Vagaroの情報漏えいで暗号鍵取得が明らかに：ワシントン州法と通知内容の分析"
genre: "article"
url: "https://complexdiscovery.com/vagaro-told-washington-the-attacker-took-the-key-to-its-stored-passwords/"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "記事が紹介する侵入・データ取得・AI利用の経緯はVagaro自身の規制当局提出書面等に基づく当事者報告で、独立したフォレンジック検証ではない。記事記載のデラウェア州の影響件数は人かアカウントか不明と記事自身が指摘している。Vagaroサポートページは記事執筆者の取得時にボット検査で直接確認できなかったと記事に記載。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137560056623407314"]
fetched_at: "2026-12-28T15:27:32.992376+00:00"
---

# Vagaroの情報漏えいで暗号鍵取得が明らかに：ワシントン州法と通知内容の分析

## テーマ

- Vagaroの情報セキュリティ事故について、ワシントン州司法長官への提出書面、顧客向け通知、ワシントン州法を対照し、保存パスワードの復号鍵も取得されたとの会社報告と通知内容の差を解説する記事。

## 著者の主張

- 記事は、Vagaroが暗号化済みパスワードとそれを復号できる鍵ファイルの取得を州当局に報告した一方、顧客向け通知では鍵や暗号化に触れていないと説明する。また、州法は暗号鍵が取得された場合にも通知要件が適用され得るとし、AIツールが使われたとの会社の説明には具体的なツールや使用方法が示されていないため、事業者のインシデント対応ではその説明を支えるログや調査記録を確認する問いが有用だと論じる。これらの侵害内容とAI使用は会社側の報告であり、独立検証済みの事実とは区別する。

## 裏取り・注意点

- 記事の公開日は2026-12-27。記事がリンクするVagaroのワシントン州司法長官宛書面は、2026-10-23の不審活動、暗号化パスワードへのアクセス、2026-12-07に判明した復号鍵ファイルの取得、パスワードが復号または使用された証拠を現時点で確認していないとの会社報告を記載する。同書面には「the unauthorized party also obtained a file containing the key that can be used to decrypt the stored account passwords」とある。州法の条文は、復号手段が不正取得された場合に暗号化情報の通知義務が残る旨を定める。記事は、デラウェア州の総数が人かアカウントか不明であること、VagaroがAIツールの詳細を示していないこと、州への通知時期の間隔について提出書面に法定例外との関係が説明されていないことも記している。実際の侵入経路、AIツールの役割、パスワードの復号・悪用の有無は独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://complexdiscovery.com/vagaro-told-washington-the-attacker-took-the-key-to-its-stored-passwords/
Vagaroによるワシントン州司法長官宛通知書（2026-12-21）: https://agportal-s3bucket.s3.amazonaws.com/databreach/BreachA44621.pdf
ワシントン州法 RCW 19.255.010: https://app.leg.wa.gov/RCW/default.aspx?cite=19.255.010
Vagaro顧客向け通知（デラウェア州司法長官サイト掲載）: https://attorneygeneral.delaware.gov/wp-content/uploads/sites/50/2026/12/Vagaro-Individual-Notice-Template.pdf

## 変更履歴

- 2026-12-28: 初回登録
