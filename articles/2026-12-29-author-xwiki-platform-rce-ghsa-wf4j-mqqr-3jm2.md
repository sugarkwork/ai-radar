---
name: "XWiki Platform: ダッシュボードガジェットのタイトル経由のゲストRCE（GHSA-wf4j-mqqr-3jm2）"
genre: "article"
url: "https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-wf4j-mqqr-3jm2"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "アドバイザリではdashboard-macroの修正版として16.10.18、17.10.9、18.4.0を列挙している一方、別のrendering-macro-dashboard項目には修正版が記載されていない。影響範囲や修正状況は導入コンポーネントごとに確認が必要。独立した実機検証は行っていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113297039999288"]
fetched_at: "2027-01-01T22:39:47.436538+00:00"
---

# XWiki Platform: ダッシュボードガジェットのタイトル経由のゲストRCE（GHSA-wf4j-mqqr-3jm2）

## テーマ

- XWiki dashboard gadget titleの処理に起因する、ゲスト利用者から悪用可能なリモートコード実行の脆弱性（CVE-2026-161903）。

## 著者の主張

- XWiki公式アドバイザリは、ダッシュボードテンプレートがXWiki文書のタイトルを翻訳文に挿入し、その翻訳がテンプレート作者の特権で評価されるため、リモートスクリプト実行につながると説明している。ゲスト利用者でも悪用でき、XWiki Standard 3.0-milestone-1以降に影響すると記載。dashboard-macroの修正版は16.10.18、17.10.9、18.4.0。修正はダッシュボードガジェットタイトルでのXWiki Syntaxサポートを無効化するもので、既知の回避策はアップグレード以外にないとしている。

## 裏取り・注意点

- 一次資料で確認した内容は、著者が示す脆弱性の仕組み、影響、修正版、回避策の説明。これは独立した実機検証の結果ではない。アドバイザリには別パッケージorg.xwiki.platform:xwiki-platform-rendering-macro-dashboardも対象として記されるが、同項目のpatched versionsはNoneとなっているため、導入コンポーネントと修正状況の確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- XWiki公式セキュリティアドバイザリ: https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-wf4j-mqqr-3jm2

## 変更履歴

- 2027-01-01: 初回登録
