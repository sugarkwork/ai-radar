---
name: "EspHub MCP接続・ESP32デバイス管理手順"
genre: "mcp-server"
url: "https://esphub.ai/SKILL.md"
pricing: "unknown"
pricing_detail: "公式手順書とトップページで料金条件を確認できず。"
signup_required: true
flags: ["unverified"]
risk_notes: "料金は確認できず不明。公式手順書には初回セットアップに物理USB接続が必要とある。投稿にある「20分でブタのキャラクターアニメーションを作成」という説明は、確認した公式手順書の機能説明では裏付けられない。"
type: "link"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/e7h4nz/status/2126149883078095174"]
fetched_at: "2027-01-01T00:00:00+09:00"
---

# EspHub MCP接続・ESP32デバイス管理手順

## 目的

- コーディングエージェントをEspHubのリモートMCPサーバーに接続し、ESP32デバイスの確認・登録・ファームウェア管理を行うための公式手順書。

## 何ができるか

- 公式手順書は、Streamable HTTP経由のMCP接続、Clerk OAuthのAuthorization Code＋PKCE（S256）とCIMDを使った認証、ESP32の初回USBセットアップ、Wi-Fi接続、OTAでのアプリ導入・更新、接続やUSBのトラブル対応を記載。初回セットアップには物理USB接続が必要で、Wi-Fi接続後はOTAを利用できる。対応クライアントやボード、実際の操作結果は環境に依存し、ここでは独立した実機確認をしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 不明。確認した公式資料に料金の記載を確認できなかった。

## 登録の要否

- MCP接続時にブラウザーでサインインし、アクセスを承認する手順が公式資料に記載されている。

## 変更履歴

- 2027-01-01: 初回登録
