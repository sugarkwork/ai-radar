---
name: "Meet the GameDriver MCP Server"
genre: "mcp-server"
url: "https://gamedriver.ai/blog/2026/august/gamedriver-mcp-server"
published: "2026-08-26"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2137866238760026450"]
fetched_at: "2026-12-29T16:57:31.552351+00:00"
---

# Meet the GameDriver MCP Server

## テーマ

- GameDriver 2026.08のMCP Serverを使い、AIアシスタントから実行中のUnity・Unrealゲームを調べ、テストを作成するための公式解説。

## 著者の主張

- GameDriverによると、アシスタントはオブジェクト階層やネストしたプロパティを調べ、HierarchyPathを解決し、API経由で入力や値の取得を行える。Unityでは仮想入力デバイスを作成でき、Unrealでは値を型付きで取得できるとしている。階層の書き出し後の探索にも対応するという。

## 裏取り・注意点

- 公式設定ガイドには、Windows・macOSでClaude Desktopの設定ファイルにTest Assistantの実行ファイルと`--mcp`を登録し、Claudeを再起動する手順と、Claude Codeの登録手順がある。ライブ探索には接続されたゲームが必要。生成されたテストや結果の判断は利用者が行う。unverified：実用性・再現性は実機で確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [GameDriver公式記事](https://gamedriver.ai/blog/2026/august/gamedriver-mcp-server)、[GameDriver MCP設定ガイド](https://kb.gamedriver.ai/gamedriver-mcp-configuration)、[2026.08 Test Assistant変更履歴](https://kb.gamedriver.ai/2026-08-test-assistant-changelog)

## 変更履歴

- 2026-12-29: 初回登録
