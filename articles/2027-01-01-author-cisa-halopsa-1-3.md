---
name: "CISA、HaloPSAの悪用確認済み脆弱性に1月3日までの対応を指示"
genre: "article"
url: "https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "CISAのリンク先は今回取得できず、CISA側の記載との独立照合は未完了です。記事中のHaloによる調査状況・自動スキャンの説明は同社の報告として記載されており、独立実測ではありません。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2139002281827979769"]
fetched_at: "2027-01-01T17:01:22.710836+00:00"
---

# CISA、HaloPSAの悪用確認済み脆弱性に1月3日までの対応を指示

## テーマ

- HaloPSAのCVE-2026-160777と、米CISAによるKEV掲載および連邦機関への対応期限。

## 著者の主張

- 記事は、CISAが脆弱性の悪用を確認してKEVに追加し、連邦機関に2027年1月3日までの修正適用を求めたと報じています。HaloPSAの修正版として安定版2.250.115、ベータ版2.264.9を挙げています。またHaloは、未修正のセルフホスト環境での悪用を認め、試用環境を一時停止し、SSOまたはMFAの強制やAPIアプリケーションの権限確認を推奨したと記事は伝えています。

## 裏取り・注意点

- 記事本文で、CISAの説明として/api/Ticketsエンドポイントの認証迂回と、攻撃者がチケット取り込み機能を介してSQL操作を行える可能性を確認しました。Haloが報告した自動スキャンや個別インシデントの調査状況は、記事に記載された同社の説明です。CISA公式リンク先は今回取得できず、独立照合できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- The Hacker News「CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation」

## 変更履歴

- 2027-01-01: 初回登録
