---
name: "Give Your SAP ABAP Editor a Google AI Agent: Antigravity + SAP ADT in Eclipse, Step by Step Guide"
genre: "article"
url: "https://community.sap.com/t5/technology-blog-posts-by-members/give-your-sap-abap-editor-a-google-ai-agent-antigravity-sap-adt-in-eclipse/ba-p/14532123"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "記事の接続例・編集フローと、作者が述べるテストシステムでの動作例は独立検証されていない。SAP公式資料はADT MCPサーバーのローカルHTTP接続とBearer token認証を説明する一方、この記事固有のAntigravity Eclipse設定や全手順の実用性までは確認できていない。記事に記載されたEclipse版、OS、ライセンス条件は環境や時点に依存するため、導入前に各公式資料で確認が必要。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ttakanas/status/2130810948135051484"]
fetched_at: "2026-12-28T07:51:38.858829+00:00"
---

# Give Your SAP ABAP Editor a Google AI Agent: Antigravity + SAP ADT in Eclipse, Step by Step Guide

## テーマ

- Google AntigravityをEclipseのSAP ABAP Development Tools（ADT）に接続し、ADT MCPサーバーを介してABAPオブジェクトの編集を支援させる手順。

## 著者の主張

- 著者は、Google Cloud/Gemini Enterpriseの準備、EclipseとADTの導入、Antigravity拡張の設定、ADT MCPサーバーの有効化と接続、AGENTS.mdルールの追加、テスト変更のレビューと有効化までを案内している。記事では、変更を非アクティブ状態で確認し、差分比較・構文検査・ATC・ABAP Unitを実行してから利用者が有効化する流れを紹介。また、著者はテストシステムでの例を報告しているが、独立した実測結果ではない。

## 裏取り・注意点

- SAP公式資料はADT MCPサーバーがローカルでHTTP transportを使い、Bearer token認証を用いる設定を説明している。これは記事のMCP接続の基本説明を支えるが、記事にあるAntigravity固有のEclipse画面や全設定手順、編集結果を個別に検証するものではない。記事内でも利用できるツールはSAPリリース、ADT版、環境で異なるとしている。実用性・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文の手順・公開日：[SAP Community記事](https://community.sap.com/t5/technology-blog-posts-by-members/give-your-sap-abap-editor-a-google-ai-agent-antigravity-sap-adt-in-eclipse/ba-p/14532123)。ADT MCPサーバーのローカルHTTP接続とBearer token認証：[SAP Help Portal](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/configuring-adt-mcp-server-ed94320814734d97801f51a5b6deb802)。

## 変更履歴

- 2026-12-28: 初回登録
