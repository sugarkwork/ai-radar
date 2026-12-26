---
name: "AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise"
genre: "article"
url: "https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/"
published: "2026-10-21"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2132638035812700390"]
fetched_at: "2026-12-26T12:00:05.958864+00:00"
---

# AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise

## テーマ

- ARTEXを利用したStorm-0940の攻撃活動と、ConnectWise Cloud Backupをめぐるサプライチェーン侵害について、Microsoftが観測・分析した内容をまとめたセキュリティ調査記事。

## 著者の主張

- Microsoftは、Storm-0940がARTEXで偵察、パスワードスプレー、OAuthアプリ悪用などを自動化し、複数の標的で初期標的化からクラウド特権アクセスまで3時間未満だった事例を確認したと報告している。また、ConnectWiseの複数のクラウドアプリの認証情報が侵害された後、既存のアプリ権限を使った顧客環境へのアクセスがあったと評価している。これらはMicrosoftの調査結果・評価としての記事記述であり、独立した実測結果ではない。

## 裏取り・注意点

- 記事には、サービスプリンシパルのサインイン、Microsoft Graphの監査活動、アプリ資格情報や権限の変更を調査する手順とAdvanced Huntingのクエリ例がある。認証成功や対象アプリの存在だけでは侵害やデータ流出を意味しないとも説明している。攻撃の帰属や影響範囲はMicrosoftの評価・観測に基づく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Microsoft Security Research and Microsoft Threat Intelligence, “AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise” (2026-10-21)。

## 変更履歴

- 2026-12-26: 初回登録
