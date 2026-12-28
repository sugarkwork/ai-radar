---
name: "USN-9926-1: Anacronの脆弱性とUbuntu 26.10向け修正"
genre: "article"
url: "https://ubuntu.com/security/notices/USN-9926-1"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "通知が対象として挙げるのはUbuntu 26.10。Debian testing・unstableが対象外であることは、このUbuntu通知では確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ueo0j/status/2137362850893255060"]
fetched_at: "2026-12-28T03:40:54.737366+00:00"
---

# USN-9926-1: Anacronの脆弱性とUbuntu 26.10向け修正

## テーマ

- Ubuntu 26.10におけるAnacronの脆弱性と修正。

## 著者の主張

- Ubuntuの通知によると、Anacronのジョブスクリプトハッシュ検証コードに隠れたバックドアがあり、ローカルの攻撃者が管理者権限で任意コードを実行できる可能性がある。修正には通常のシステム更新を行い、Ubuntu 26.10ではanacron 2.3-50ubuntu1.1以降に更新する。

## 裏取り・注意点

- 上記の脆弱性説明、対象リリース、修正版はUbuntu公式通知で確認した。候補投稿はDebian testing・unstableも対象と述べるが、この資料はUbuntuのみを扱うため、その範囲はここでは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Ubuntu Security Notice USN-9926-1。

## 変更履歴

- 2026-12-28: 初回登録
