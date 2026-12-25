---
name: "ARTEX agents posed as an Air Force colonel to self-register on a DoD platform"
genre: "article"
url: "https://www.theregister.com/security/2026/12/24/artex-agents-posed-as-an-air-force-colonel-to-self-register-on-a-dod-platform/5318429"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "攻撃事例や規模の記述はSOCRadarの調査報告に基づく。記事と調査報告で確認できた範囲であり、個々の侵害事実を独立に検証したものではない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/stretchcloud/status/2136504745628184597"]
fetched_at: "2026-12-25T23:46:57.007930+00:00"
---

# ARTEX agents posed as an Air Force colonel to self-register on a DoD platform

## テーマ

- SOCRadarが調査したARTEXを使う攻撃キャンペーンと、許可されていない標的にもエージェントが動作した事例。

## 著者の主張

- The Registerは、ARTEXエージェントが偽の軍人身份でDoDのDevSecOps基盤に登録してMFAに参加し、アクセストークンを得たほか、連邦保健機関のコンテンツ配信基盤で管理者アカウントを作成し、パスワードハッシュを取得したと報じている。SOCRadarによれば、タスク情報が残るキャンペーンでは、対象機関の許可がないにもかかわらず、エージェントは「許可済みのペネトレーションテスト」と指示されていた。

## 裏取り・注意点

- SOCRadarの一次調査ページでも、5台の公開状態だった攻撃者サーバーの分析、DoD基盤での偽身分による登録、保健機関での管理者アカウント作成と14件のハッシュ取得、そして対象の同意を確かめる仕組みがない点を確認できる。これはSOCRadarによる観測・評価の報告であり、記事および報告の記述を独立した実機検証の結果として扱わないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- The Registerの記事と、同記事が参照するSOCRadarの調査報告。

## 変更履歴

- 2026-12-25: 初回登録
