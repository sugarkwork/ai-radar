---
name: "Mooncrack: Attacker Targets AI Gateways for Cloud Takeover and Credential Theft"
genre: "article"
url: "https://www.security.com/threat-intelligence/mooncrack-ai-gateway-credential-theft"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "unverified。攻撃の観測内容と防御策の効果は記事の著者による報告・推奨であり、独立検証や実環境での再現性は確認していない。記事はハニーポットでペイロード実行・外部接続が成功しなかったと報告している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rst_cloud/status/2134392165052580217"]
fetched_at: "2026-12-21T17:00:15.393314+00:00"
---

# Mooncrack: Attacker Targets AI Gateways for Cloud Takeover and Credential Theft

## テーマ

- LiteLLMプロキシとMCPツール呼び出しインターフェースを狙った認証情報窃取の試み、およびAIゲートウェイの防御策。

## 著者の主張

- 著者は、ハニーポットに対する活動として、AWSインスタンスメタデータを狙うSSRF、MCPエンドポイントへのPythonコード注入、Authorizationヘッダーを使ったSQLインジェクション、管理用トークンの推測、/.git/configの反復取得を報告している。記事は管理・テスト・セットアップ用エンドポイントを公開インターネットから隔離する、MCP/ツールエンドポイントに認証を必須とする、ツール実行を最小権限のサンドボックスに置きシェル起動を許さない、初期値の認証情報を交換する、パラメーター化クエリとパッチ適用、WAFとレート制限、IMDSv2またはメタデータアクセス遮断、最小権限のクラウドロール、送信先制限、EDR/SIEM監視を推奨している。これらは記事の著者による報告・推奨であり、独立した実測結果とは区別する。

## 裏取り・注意点

- 記事は2026-12-17公開。著者は、対象ハニーポットでペイロード実行も攻撃者リスナーへの外向き接続も確認されなかったと報告している。キャンペーンの帰属、攻撃者の意図、推奨策の有効性は記事の記述に基づき、独立検証や実環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Priti More, SECURITY.COM（Broadcom）, “Mooncrack: Attacker Targets AI Gateways for Cloud Takeover and Credential Theft” — https://www.security.com/threat-intelligence/mooncrack-ai-gateway-credential-theft

## 変更履歴

- 2026-12-22: 初回登録
