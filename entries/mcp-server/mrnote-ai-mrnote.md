---
name: "MRNote"
genre: "mcp-server"
url: "https://github.com/mrnote-ai/MRNote"
flags: ["unverified"]
risk_notes: "Word・Excel・PowerPointの保存互換性や共同編集の動作は作者の説明に基づく。提供されたREADMEは末尾が途中で切れており、ローカル構築の全要件は不明。"
repo: "mrnote-ai/MRNote"
stars: 4294
forks: 273
open_issues: 0
size_kb: 196544
language: "TypeScript"
created: "2026-12-02"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 24
commits_90d: 24
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xGky/status/2136266173767622985"]
fetched_at: "2026-12-25T02:22:45.152053+00:00"
---

# MRNote

## 出来ること

- ノート、Wiki、無限キャンバス、データベース、カレンダーをまとめる。作者によると、Officeファイルをキャンバス上で編集でき、MCP経由で文書の作成・取得・更新・書き出しができる。AIによる変更の事前表示と取り消しにも対応すると説明されている。

## 目的・背景

- ノート、図解、表計算、文書を同じ作業空間に配置し、AIエージェントからも編集できるようにするプロジェクト。READMEによると、MR Officeのエディターと開発者向け機能を引き継いでいる。

## 依存関係

- READMEのMCP接続例ではnpxとmroffice-mcpを使用する。ホスト型エンドポイントへの接続ではアカウントへのサインインが必要と記載されている。

## 実行条件

- Claude CodeまたはCodexのMCP登録コマンドが掲載されている。インストール不要の接続先として https://mcp.mroffice.ai/mcp も案内されている。OS別要件や必要バージョンは提供されたREADMEの範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CodexではREADMEに従い `codex mcp add mroffice -- npx -y mroffice-mcp` を実行する。Claude Codeでは `claude mcp add mroffice -- npx -y mroffice-mcp` を使用する。ホスト型を選ぶ場合は案内されたMCPエンドポイントに接続してサインインする。

## 変更履歴

- 2026-12-25: 初回登録
