---
name: "Google Workspace MCPサーバーと公式CLI「gwscli」の一般提供、接続・初期設定手順"
genre: "article"
url: "https://gihyo.jp/article/2026/11/google-workspace-mcp-and-cli"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "Googleの公式資料では、AIエージェントによる初期設定フローは実験段階で、macOS上のGoogle Antigravityでのみエンドツーエンド試験済みとされている。Linux・WindowsおよびClaude Code・Codexでの同フローの試験状況には制限がある。記事に記載された記事公開時点の情報と、2026-12-29に確認した現行資料には差が生じる場合がある。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/east_k1mitsu/status/2125548656556478817"]
fetched_at: "2026-12-28T19:32:17.585451+00:00"
---

# Google Workspace MCPサーバーと公式CLI「gwscli」の一般提供、接続・初期設定手順

## テーマ

- Google Workspaceの8サービス（Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks）向けMCPサーバーと公式CLI「gwscli」の紹介。MCPクライアントからの接続、CLIのOAuth初期設定、サービス認証、Driveへのファイルアップロード手順を扱う。

## 著者の主張

- 著者は、MCPサーバーへの直接接続とCLI利用の概要、Google CloudプロジェクトやOAuthクライアントの設定、`gwscli auth setup`・`gwscli auth login`による認証、Driveへのアップロード例を説明している。機能や利用上限などの記事内の説明は、記事およびGoogleの資料に記載された内容として扱う。

## 裏取り・注意点

- GoogleのCLI公式ガイドは、OAuth 2.0認証、Personal modeのセットアップ、サービス/API有効化、サービス別の認可手順を掲載している。公式ガイドでは、実験的なエージェント実行セットアップはmacOS上のGoogle Antigravityでのみエンドツーエンド試験済みで、Linux・WindowsやClaude Code・Codexでは未検証と明記されている。これはそのセットアップフローの試験範囲に関する説明であり、CLI全体の対応OSとは区別する。記事の手順自体の独立した実機再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日：[技術評論社の記事](https://gihyo.jp/article/2026/11/google-workspace-mcp-and-cli)。機能・認証・セットアップ条件：[Google Workspace CLI公式ガイド](https://developers.google.com/workspace/guides/workspace-cli)。

## 変更履歴

- 2026-12-28: 初回登録
