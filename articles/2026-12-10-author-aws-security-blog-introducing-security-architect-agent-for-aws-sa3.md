---
name: "AWS Security Blog: Introducing Security Architect Agent for AWS (SA3)"
genre: "article"
url: "https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "unverified。記事中の負荷試験結果や機能・効果はAWS著者の報告であり、独立実測ではない。記事はAI生成の設計・計画・推奨が不完全または不正確な場合があるとし、準拠性の認証・証明にはならないと説明している。ライセンス名は記事中でプレースホルダー表記のため確定できない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maneeshsit/status/2131315621594071326"]
fetched_at: "2026-12-27T18:42:30.024600+00:00"
---

# AWS Security Blog: Introducing Security Architect Agent for AWS (SA3)

## テーマ

- AWS Security Reference Architecture（AWS SRA）に沿った評価・設計・実装計画をAIコーディングアシスタントのワークフローに組み込む、Security Architect Agent for AWS（SA3）の紹介。

## 著者の主張

- AWS著者によると、SA3はローカルで動作するMCPサーバーで、AWS OrganizationsやGuardDuty、Security Hub CSPM、AWS Config、CloudTrailの構成を読み、AWS SRAベースのチェックと組織の現状に合わせた計画を支援する。独自のモデルは持たず、設計・計画・図の生成はMCPクライアント側のモデルが行う。AWSは約300アカウントの社内負荷試験で評価が約1分、優先順位付きの計画が2分未満だったと報告しているが、結果は環境要因で変動するとしている。

## 裏取り・注意点

- 記事に記載された導入手順は、Security Toolingアカウントにオペレーターロールを作成し、管理アカウントからStackSetsでメンバーアカウントへ読み取り専用ロールを展開、必要に応じてBedrock Knowledge Basesを構成してコーパスを取り込み、リリースタグからMCPサーバーを導入しクライアントに登録する流れ。実行にはuv、git、MCPクライアント等が必要とされ、記事はKnowledge Baseをap-southeast-1およびus-west-1に現時点で配置できないと記載している。AWSはAI生成物が不完全・不正確な場合があること、コンプライアンス評価・認証・証明を行うものではないこと、監査でマッピングを使う前に規格原文を確認することを明記。手順および性能は記事に基づくもので、独立した実用・再現性の確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [AWS Security Blog — Introducing Security Architect Agent for AWS](https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/)

## 変更履歴

- 2026-12-27: 初回登録
