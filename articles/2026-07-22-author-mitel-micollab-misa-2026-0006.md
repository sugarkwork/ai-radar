---
name: "Mitel MiCollab コマンドインジェクション脆弱性アドバイザリ MISA-2026-0006"
genre: "article"
url: "https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0006"
published: "2026-07-22"
flags: ["unverified"]
risk_notes: "投稿記載のCVE-2026-158924と公開日（12月23日）は公式アドバイザリと一致しない。Mitelのページは公開日を2026-07-22とし、CVEは未割当で申請中と記載。修正版は10.3 (10.3.0.18)以降に加え、10.2 SP1 FP2および9.8 SP3 FP2向けパッチも案内されている。投稿のCVE番号・日付の根拠はこの資料では確認できない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135933686323507542"]
fetched_at: "2026-12-24T05:02:39.989320+00:00"
---

# Mitel MiCollab コマンドインジェクション脆弱性アドバイザリ MISA-2026-0006

## テーマ

- Mitel MiCollabのAudio, Web, and Video Conferencing (AWV) コンポーネントに関するコマンドインジェクション脆弱性と、影響版・修正方法を示す公式セキュリティアドバイザリ。

## 著者の主張

- Mitelは、パラメーターのサニタイズ不足により、認証されていない攻撃者が任意のコマンドを実行し、システムを制御する可能性があると説明。影響製品の更新先としてMiCollab 10.3 (10.3.0.18)以降を案内し、10.2 SP1 FP2 (10.2.1.205)と9.8 SP3 FP2 (9.8.3.203)向けのパッチも提供すると記載している。

## 裏取り・注意点

- 公式ページでは脆弱性を内部追跡ID MTLVULN-1694で示し、CVE識別子は申請済みだが未割当としている。投稿本文のCVE-2026-158924および12月23日公開という記載とは食い違う。投稿にある「10.3より前」という範囲だけでは公式表の細かな対象版とパッチ選択肢を表しきれない。記事は公式告知の内容を確認したもので、実機での再現や修正適用の独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mitel公式「Mitel Product Security Advisory MISA-2026-0006」: https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0006

## 変更履歴

- 2026-12-24: 初回登録
