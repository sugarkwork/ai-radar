---
name: "Citrix Endpoint Managementクラウド侵害と認証情報のローテーション勧告"
genre: "article"
url: "https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "Citrixの告知とThe Hacker Newsの記事で主要な侵害内容と推奨対応を確認。Citrix自身の告知は当事者による報告であり、独立した実地検証ではない。被害組織数、持ち出された情報の悪用・復号状況、攻撃者は公表資料で確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137841093198909726"]
fetched_at: "2027-01-01T15:02:46.413644+00:00"
---

# Citrix Endpoint Managementクラウド侵害と認証情報のローテーション勧告

## テーマ

- Citrix Endpoint Management（CEM）クラウド環境への侵入と顧客データの複製、およびクラウド利用者と自社運用XenMobile Server利用者に向けた対応。

## 著者の主張

- 著者は、CEMクラウド利用者全員に、サービスに設定したAPIキー・トークン、証明書、ディレクトリ認証情報、端末ポリシーで配布したWi-Fi/VPNパスワードの更新を勧めている。また2026年12月24日以降の登録端末・アカウントの不審な活動確認、フィッシングへの注意、個人情報の通知義務の検討を挙げる。自社運用XenMobile Serverは10.15 Rolling Patch 15 Hotfix以降または10.16 Rolling Patch 10 Hotfix以降を適用するよう記載。Citrixはクラウド側の脆弱コンポーネントを除去済みとしているが、顧客自身が設定した秘密情報の更新は別途必要と記事は説明する。

## 裏取り・注意点

- Citrixのインシデント告知は2026年12月24日にCEMクラウド本番環境へ不正アクセスがあり顧客データが複製されたこと、一部の顧客が影響を受けたこと、保存された認証情報・トークン・証明書・鍵などが含まれ得ることを記載。全CEMクラウド利用者への7項目の推奨対応と、自社運用XenMobile Serverへのパッチ適用推奨も確認できる。The Hacker News記事は、未対策のXenMobile Serverで悪用が観測されたこと、および10.15 RP15 Hotfix以降・10.16 RP10 Hotfix以降を適用先として記載している。Citrix一次資料の告知内容と概ね整合する。被害件数、持ち出された情報の悪用・復号、攻撃者の特定は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html
Citrix インシデント告知: https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/
Citrix セキュリティ情報 CTX697472: https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697472&articleURL=Citrix_Security_Advisory_for_Impact_of_CVE_2026_90436_on_Citrix_Endpoint_Management_XenMobile_Server

## 変更履歴

- 2027-01-01: 初回登録
