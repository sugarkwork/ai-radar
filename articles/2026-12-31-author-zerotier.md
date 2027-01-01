---
name: "ZeroTierの侵害とネットワーク再作成の推奨"
genre: "article"
url: "https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "記事公開時点の報道内容。ZeroTierはホスト型コントローラー鍵へのアクセス有無を確認できておらず、その悪用の証拠もないとしている。移行手順はネットワーク設定・端末の接続状態・契約プランにより作業が変わる。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138861469236367513"]
fetched_at: "2027-01-01T06:17:46.924204+00:00"
---

# ZeroTierの侵害とネットワーク再作成の推奨

## テーマ

- ZeroTierが公表した2026年12月のセキュリティ侵害と、利用者に向けたネットワーク再作成などの対応案を扱うニュース記事。

## 著者の主張

- 記事は、Legacy Centralの未知の脆弱性を悪用したとみられる不正アクセスが2026年12月18日から22日に発生し、内部ネットワーク、データベース、限定的な請求データ、コードリポジトリに及んだ可能性があると報じる。記事によれば、ZeroTierは認証情報・セキュリティキーのローテーション、脆弱性修正、新サーバー展開、監視強化を行い、利用者にネットワーク再作成と全端末の移行、MFA再設定、アカウントの監視を推奨した。

## 裏取り・注意点

- ZeroTierの公式告知は、不正アクセスの期間と影響範囲、Legacy Centralのゼロデイとみられる脆弱性、ホスト型コントローラー鍵へのアクセス可能性を説明している。鍵が実際にアクセスされたかは確認できず、悪用の証拠もないとしている。公式移行ガイドには新ネットワークの作成、端末の参加・認証、接続確認、旧ネットワーク削除までの手順と、IP・MAC・IPv6アドレスやルート等の変更点が記載されている。記事は報道記事であり、公式ガイドにあるプラン制限、リモート端末の切断リスク、旧ネットワーク削除前の移行確認などの詳細は別途確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html
ZeroTier公式のインシデント告知: https://status.zerotier.com/posts/details/PEAUZTB
ZeroTier公式のネットワーク再作成・端末移行ガイド: https://docs.zerotier.com/recreate-network/

## 変更履歴

- 2027-01-01: 初回登録
