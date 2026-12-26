---
name: "Upoch Guard MCPのTelegram承認とキルスイッチ"
genre: "mcp-server"
url: "https://upoch.tech/docs/mcp#approvals"
published: "2026-11-22"
flags: ["unverified"]
risk_notes: "公式ドキュメントの記載に基づく紹介であり、ここでは実機動作を独立検証していない。公式サイトはUpochコントラクトが未監査と記載している。投稿の「mainnetでのテスト」や個別のオンチェーン結果は投稿者の報告として扱い、独立実測とはみなさない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/upochtech/status/2124435381680734586"]
fetched_at: "2026-12-26T23:19:01.962456+00:00"
---

# Upoch Guard MCPのTelegram承認とキルスイッチ

## テーマ

- Upoch GuardをMCPサーバーとして使うエージェントのTelegram承認とキルスイッチ。

## 著者の主張

- Upochの公式ドキュメントでは、所有者が設定した金額しきい値を超える支払いについてTelegramで承認を待ち、拒否または応答なしの場合は署名せず、/killで新しいアクションを停止できると説明している。所有者の端末から設定し、エージェントには設定を変更するツールを与えないとしている。

## 裏取り・注意点

- 公式ドキュメントにある導入手順は、Node.js 24以降の環境で@upoch/guardをインストールし、upoch approvals pairを実行するもの。ドキュメントは承認ペアリングが所有者鍵で署名され、トランザクションやガスを要しないと説明する。拒否や応答なしでは署名せずBLOCKEDとして記録し、Upochに接続できない場合は実行しないという仕様も記載されている。実機動作は独立検証していない。公式サイトはコントラクトが未監査と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Upoch公式 [MCP server: Telegram approvals and kill switch](https://upoch.tech/docs/mcp#approvals)。公開日は公式Changelogの「Telegram approvals and kill switch in the MCP server」項目（2026-11-22）で確認。

## 変更履歴

- 2026-12-26: 初回登録
