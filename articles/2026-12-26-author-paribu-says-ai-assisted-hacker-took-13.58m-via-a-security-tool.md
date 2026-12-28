---
name: "Paribu says AI-assisted hacker took $13.58M via a security tool"
genre: "article"
url: "https://shiftdelete.net/en/paribu-preliminary-report-attack-ai-sql-injection-github-cookie"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "Paribuの資料は予備報告で、調査継続中・一部所見が変更される可能性がある。AI利用はParibuが「合理的な疑い」として述べたもので、独立に確認された事実ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ueo0j/status/2137362850893255060"]
fetched_at: "2026-12-28T03:41:28.269223+00:00"
---

# Paribu says AI-assisted hacker took $13.58M via a security tool

## テーマ

- トルコの暗号資産取引所Paribuへの2026年12月22日の不正アクセスについて、第三者セキュリティ製品のSQLインジェクションからGitHubセッションCookie、deployアクセスキー、稼働環境へ至った経路と、ホットウォレットからの出金を報じる記事。

## 著者の主張

- 著者は、Paribuの予備報告に基づき、39件の出金が約12分間に発生し、顧客アカウントへのアクセスやブロックチェーン署名鍵の窃取は確認されていないと説明する。記事によれば、攻撃者はフィルター対象のWebリクエスト記録から従業員のGitHubセッションCookieを得て、ブラウザー画面経由で変更を送信し、deployアクセスキーを取得した。これらは記事による報告内容の要約で、独立した検証結果ではない。

## 裏取り・注意点

- Paribuの一次資料は、外部から見える技術的痕跡で第三者製品を特定し、SQLインジェクションを初期アクセスに使い、記録中のGitHub Cookieを取得したという攻撃経路を記載している。また、GitHubのWeb画面から送られた変更がGitHub自身によって署名され、攻撃者がその経路でdeployアクセスキーを得たと説明する。Paribuは攻撃者の速度などを根拠にAIの関与を主張する一方、言語モデルまたはAIベースの攻撃・セキュリティツール使用については「合理的な疑い」と記述しており、使用の確証は示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日: 2026-12-26）: https://shiftdelete.net/en/paribu-preliminary-report-attack-ai-sql-injection-github-cookie
Paribu「22 Aralık yetkisiz erişim olayı Teknik ön bulgular」（予備技術報告）: https://www.paribu.com/22-aralik-2026-on-bulgu-raporu

## 変更履歴

- 2026-12-28: 初回登録
