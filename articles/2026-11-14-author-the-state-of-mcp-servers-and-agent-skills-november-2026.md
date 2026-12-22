---
name: "The state of MCP servers and agent skills, November 2026"
genre: "article"
url: "https://hostedmcp.org/learn/state-of-mcp-november-2026"
published: "2026-11-14"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/house_of_histor/status/2121562093333979447"]
fetched_at: "2026-12-21T08:08:36.813535+00:00"
---

# The state of MCP servers and agent skills, November 2026

## テーマ

- HostedMCPのカタログを2026年11月14日時点で集計した調査。MCPサーバーの普及状況、GitHubスターの分布、接続方式、認証、ライセンス、ツール数、セキュリティ検査結果を扱う。

## 著者の主張

- HostedMCPチームは118,434件のMCPサーバーと52,147件のスキルを追跡したと報告。サーバーの63.8%はスターなしとして集計され、リポジトリ92件がスター全体の59.8%を占めるという。15,380サーバーと7,500スキルを検査し、検査対象サーバーの約1.2%に高重要度の指摘があったと述べている。選定時にはリポジトリ、ライセンス、検査報告を確認することを勧めている。

## 裏取り・注意点

- 公式記事で数値、公開日、方法の記載を確認した。unverified。元データベースの独立再集計や実用・再現性の確認は未実施。著者によれば、サーバーはMCP Registry、GitHub、npm、PyPIから収集し重複を統合。スキルはスター5以上の公開GitHubリポジトリに限定される。認証・接続方式の割合は判明した項目のみを分母とする。検査は公開データの静的なパターン照合で、コードを実行せず、誤検知もあり得る。全サーバーを検査した結果ではなく、安全性を保証する監査でもない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- HostedMCPチーム、2026-11-14公開。本文の「Methodology and limits」「What the checks found」を参照。https://hostedmcp.org/learn/state-of-mcp-november-2026

## 変更履歴

- 2026-12-22: 初回登録
