---
name: "Ivanti ITSM Cloudの認証情報流出と顧客側の対応"
genre: "article"
url: "https://threatticker.com/news/ivanti-pulls-itsm-cloud-offline-after-attackers-used-stolen-integration-secrets"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "元投稿の取得済み本文は国内の情報漏えいニュースまとめで、このIvanti記事への言及を確認できません。今回の掲載対象はidentityで指定された記事URLです。Ivantiの調査は継続中で、顧客データへの影響範囲や侵害の全容は確定していません。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135384335108968806"]
fetched_at: "2026-12-22T17:54:42.699679+00:00"
---

# Ivanti ITSM Cloudの認証情報流出と顧客側の対応

## テーマ

- Ivanti ITSM Cloudのセキュリティインシデントと、同サービスに保存していた連携用認証情報が顧客環境で使われた場合に備える対応。

## 著者の主張

- ThreatTickerは、Ivantiが2026年12月21日にITSM Cloudを停止し、顧客が共有した連携用認証情報を攻撃者が取得して、一部の顧客のMicrosoft 365環境へのサインインに使ったと報じています。記事は、ITSM Cloudに共有した認証情報の洗い出しとローテーション、Microsoft Entra ID／Microsoft 365のサインイン記録やGraph操作の確認、連携アプリの権限見直し、監査ログの保存を勧めています。これらは記事の報道・提案として記載されており、独立した実施結果を示すものではありません。

## 裏取り・注意点

- Ivantiの一次資料は、ITSM Cloud環境を停止したこと、共有認証情報を保存するデータベースへのアクセスを確認したこと、一部顧客環境で認証情報が使われたとの報告を受けたことを記載しています。また、関連する認証情報のローテーションを推奨し、優先するカテゴリとしてメール・コラボレーションとID・アクセス管理を挙げています。Ivantiは調査継続中としており、データへの影響範囲は未確定です。ThreatTicker記事内の侵害経緯や攻撃ツールに関する記述は記事およびIvantiの説明に帰属させ、独立実測とは扱いません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ThreatTicker記事（2026-12-21公開）: https://threatticker.com/news/ivanti-pulls-itsm-cloud-offline-after-attackers-used-stolen-integration-secrets
Ivanti Security Incident（一次資料）: https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident?language=en_US

## 変更履歴

- 2026-12-22: 初回登録
