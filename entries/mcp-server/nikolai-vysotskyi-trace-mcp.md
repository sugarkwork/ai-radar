---
name: "trace-mcp"
genre: "mcp-server"
url: "https://github.com/nikolai-vysotskyi/trace-mcp"
repo: "nikolai-vysotskyi/trace-mcp"
license: "MIT"
stars: 212
language: "TypeScript"
created: "2026-04-03"
updated: "2026-12-25"
forks: 3
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 62924
archived: false
flags: ["unverified"]
risk_notes: "README記載の86.9%削減は作者側が報告した測定値。品質評価は別の古いプロンプトセットで実施され、現行の再梱包コンテキストでは再測定されていないとREADMEに注記がある。リンク先の方法・再現条件は今回の添付資料に含まれず未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136406986346643592"]
fetched_at: "2026-12-25T11:26:48.178413+00:00"
---

# trace-mcp

## 出来ること

- READMEによると、trace-mcpはコードベースをインデックス化し、エージェントが参照する依存関係の回答をMCPサーバーとして提供する。READMEは183 tools、81 languages、91 framework integrationsを掲げている。デスクトップアプリは同じインデックスをGPUグラフエクスプローラーで表示すると説明されている。

## 目的・背景

- READMEは、エージェントがファイルを繰り返し読み直す代わりに、インデックスから回答を得ることを目的としていると説明する。README記載のPRレビュー入力トークン86.9%削減は作者側の測定主張であり、独立実測としては確認していない。

## 依存関係

- READMEの最短手順ではnpmを使ってグローバルインストールする。その他の依存関係は添付READMEの確認範囲では不明。

## 実行条件

- READMEはmacOS向けApple Silicon/Intelの.dmg、Windows向け.exeインストーラー、npm経由の導入を案内している。MCPクライアントとしてClaude Code、Cursor、Codex、Windsurf、Zedおよび任意のMCP clientを挙げる。詳細なOS要件や実行時依存の記載は今回の確認範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`npm install -g trace-mcp`でMCPサーバーをインストールし、`trace init`でエージェント設定を行い、対象リポジトリ内で`trace add`を実行してインデックス化する。

## 変更履歴

- 2026-12-25: 初回登録
