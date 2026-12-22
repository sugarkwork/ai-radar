---
name: "Quantum CatDV Serverのゼロデイ脆弱性に関するセキュリティ告知"
genre: "article"
url: "https://www.quantum.com/en/service-support/security-bulletins/"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "Quantumの告知本文は修正版10.8.1のリリース日を2026-12-04と記載している一方、CVE-2026-156441のCVE記録は公開日を2026-12-21としている。両日付の関係は資料上で説明されていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135017798023913738"]
fetched_at: "2026-12-22T20:05:09.073760+00:00"
---

# Quantum CatDV Serverのゼロデイ脆弱性に関するセキュリティ告知

## テーマ

- QuantumのCatDV Serverで確認された脆弱性と、確認済みインシデントに関する公式セキュリティ告知。

## 著者の主張

- Quantumは、CatDV Server 10.8.0を使用する顧客環境でセキュリティインシデントを確認し、攻撃者が不正な管理者アカウントを作成してアプリケーションへアクセスしたと説明している。同社は脆弱性を10.8.1で修正したとして、特にインターネットからアクセスできる環境に対し、速やかな更新を推奨している。告知記載の暫定回避策は、10.8.1を導入するまでCatDV Serverを一時停止すること。追加策として、サービスを非システムユーザーで実行すること、アカウントと管理者権限の確認、直接のインターネットアクセス制限、ログ確認、予期しない実行ファイルの調査を挙げている。これらはQuantumの説明・推奨であり、独立した実測結果ではない。

## 裏取り・注意点

- Quantum公式告知ページで、確認済みインシデント、CatDV Server 10.8.1での修正、暫定停止策および追加対策を確認した。告知表は影響バージョンを「All」と記載している。CVE-2026-156441記録は影響範囲を10.8.1未満とし、公開日を2026-12-21としている。公式告知本文には修正リリース日が2026-12-04とあるため、日付の差は確定できない。個別環境での再現性や対策後の実効性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Quantum公式セキュリティ告知: https://www.quantum.com/en/service-support/security-bulletins/（個別告知「Zero-day CatDV Vulnerability Allowing Unauthorized Administrator Account Creation」）
CVE記録: https://www.cve.org/CVERecord?id=CVE-2026-156441

## 変更履歴

- 2026-12-22: 初回登録
