---
name: "NotionのFireworks AIインシデントに関するセキュリティ告知"
genre: "article"
url: "https://www.notion.com/en-gb/security/advisories/security-incident-involving-a-third-party-ai-vendor"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "投稿にある日建設計の確認や顧客連絡先氏名の流出は、この告知では確認できない。告知によると、影響データにはNotion AIのInsights機能で使われたチャット記録が含まれ、その大半は投稿者やワークスペースを特定できない状態だった。告知はNotionの説明であり、個別の顧客への影響は告知だけでは確認できない。"
type: "article"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/awe0_io/status/2121166807767687667"]
fetched_at: "2026-12-10T12:40:21.344668+00:00"
---

# NotionのFireworks AIインシデントに関するセキュリティ告知

## テーマ

- Notionが公表した、第三者AI基盤サービスFireworks AIに関連するセキュリティインシデント。

## 著者の主張

- Notionの告知によると、Fireworks AIから2026年11月6日に顧客データがアクセスされた可能性の通知を受け、調査を開始。11月8日に確定した影響データを受け取り、Notion AIのInsights機能で使われたチャット記録が含まれることを確認したという。Notionは影響がワークスペースの1%未満とし、対象顧客へ連絡したと説明している。

## 裏取り・注意点

- Notionは、影響を受けたワークスペースの大半ではチャットに投稿者やワークスペースのラベルがなく、ツール呼び出しの結果も含まれなかったと説明している。影響を受けた顧客にはワークスペース内でデータを確認する手順をメールで案内し、対象期間に機密情報や認証情報を入力していた場合はローテーションを推奨している。投稿が述べる日建設計の確認および顧客連絡先氏名への言及は、この記事では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Notion公式セキュリティ告知](https://www.notion.com/en-gb/security/advisories/security-incident-involving-a-third-party-ai-vendor)

## 変更履歴

- 2026-12-10: 初回登録
