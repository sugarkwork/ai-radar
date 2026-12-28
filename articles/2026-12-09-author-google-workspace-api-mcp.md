---
name: "Google Workspace API と MCP サーバーの料金・課金ティア"
genre: "article"
url: "https://developers.google.com/workspace/guides/quota-pricing"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "投稿にある「2027年4月から大規模利用で課金」は説明が不十分。公式ガイドでは、Standard TierのGA MCPサーバーは引き続き無料・日次上限5,000回/プロジェクト/製品、Scaled TierではGmail・Calendar・Drive MCPに日次無料枠がなく、2027-04-01から成功リクエストに課金と区別している。Scaled Tierの選択により無料MCP枠がなくなる点に注意。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137377002277785882"]
fetched_at: "2026-12-28T06:11:45.020104+00:00"
---

# Google Workspace API と MCP サーバーの料金・課金ティア

## テーマ

- Google Workspace APIおよびMCPサーバーの料金モデル、利用ティア、日次クォータ、課金の仕組みを説明するGoogle公式ガイド。

## 著者の主張

- Googleの説明では、Standard Tierは無料で、Google Cloud Billingアカウントやクレジットカードなしで開始できる。一般提供中のGmail、Calendar、Drive、Docs、Sheets、Slides、Chat、TasksのMCPサーバーは、Standard Tierでプロジェクト・製品ごとに1日5,000リクエストが上限。Scaled Tierではより高いクォータを申請できる一方、Gmail・Calendar・DriveのMCPサーバーに日次無料枠はなく、2027-04-01以降は成功リクエストが課金対象となる。

## 裏取り・注意点

- 上記は記事内のGoogleによる仕様説明で、独立した実機検証ではない。投稿の「各製品5,000回」はStandard Tierの上限として公式資料と一致するが、2027年4月以降の課金はScaled TierのGmail・Calendar・Drive MCPに関する記述であり、全8製品のStandard Tierがその日から課金されるという意味ではない。Standard Tierでは無料利用と日次上限が続くとガイドに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google for Developers「Understand Google Workspace API and MCP server pricing and billing tiers」: https://developers.google.com/workspace/guides/quota-pricing

## 変更履歴

- 2026-12-28: 初回登録
