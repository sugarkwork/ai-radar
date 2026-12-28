---
name: "Frappe Cloud security incident: customer response checklist"
genre: "article"
url: "https://docs.frappe.io/cloud/security-incident-2026-12-23"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "影響範囲のフォレンジック調査と詳細報告は公式記事の記載時点で進行中。個別サイトへの影響や顧客データへのアクセス範囲は確定していない。サーバー復旧状況などは更新されるため、最新情報は公式記事で確認すること。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137073902086168739"]
fetched_at: "2026-12-28T05:26:58.547690+00:00"
---

# Frappe Cloud security incident: customer response checklist

## テーマ

- Frappe Cloudのセキュリティインシデントと、利用者向けの確認・対応手順。

## 著者の主張

- Frappeは、2026年12月23日にソフトウェアの脆弱性を悪用した不正アクセスを検知し、内部システム、Frappe Cloud基盤、顧客サイトにアクセスされ、顧客サイトに保存された認証情報が収集されたと説明している。調査上、攻撃は高度に自動化され、AIエージェントが主に関与したとみられ、LLM事業者などのAPIキー取得が主目的だった可能性があるとしている。Frappeは事案を封じ込めたと述べる一方、顧客環境への影響評価は継続中としている。

記事はFrappe Cloud利用者に、(1) 外部サービス側で第三者認証情報を失効させて再発行する、(2) 12月23日以降の利用量・請求を確認する、(3) ダッシュボードのChange encryption keyでサイト暗号化キーを変更する、(4) サイト内に保存した認証情報も新しいものへ置き換える、(5) 全利用者のログインパスワードを変更する、(6) Activity Logなどで不審なアカウント、権限、APIキー、Server Scriptを確認する、という対応を案内している。暗号化キー変更だけでは既に複製された外部認証情報は無効にならないとも明記している。

## 裏取り・注意点

- この記事はFrappe Cloudの公式インシデント資料で、上記の状況説明と対応手順の出典そのもの。独立した実機検証は行っていない。記事中のAIエージェント関与や攻撃目的はFrappeの調査上の見解であり、独立実測として扱わない。個別顧客サイトの影響や顧客業務データへのアクセス範囲は、記事の記載時点で調査中。更新履歴には12月28日のVirginiaサーバー復旧更新も表示されるため、時点依存の運用情報は公式ページで再確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Frappe Cloud公式「Security Incident 2026-12-23」: https://docs.frappe.io/cloud/security-incident-2026-12-23

## 変更履歴

- 2026-12-28: 初回登録
