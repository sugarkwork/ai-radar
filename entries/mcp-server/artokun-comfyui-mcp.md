---
name: "comfyui-mcp"
genre: "mcp-server"
url: "https://github.com/artokun/comfyui-mcp"
repo: "artokun/comfyui-mcp"
license: "MIT"
stars: 946
language: "TypeScript"
created: "2026-02-15"
updated: "2026-11-19"
forks: 151
open_issues: 71
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 95202
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Y0urDumble/status/2119456820758524021"]
fetched_at: "2026-11-22T13:33:14.177645+00:00"
---

# comfyui-mcp

> 出典の確認日時: 2026-11-22 13:32 UTC ～ 2026-11-22 13:33 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、ComfyUI向けのMCPサーバーとライブサイドバーエージェントを提供する。画像・動画・音声の生成、ワークフローの作成・実行、モデルとカスタムノードの管理、自然言語による稼働中グラフの編集を掲げている。LLM ArenaでComfyUIタスク上のモデルを評価する機能も記載されている。

## 目的・背景

- READMEでは、単にプロンプトを転送する接続役ではなく、グラフをノード単位で作成・編集し、ワークフローを反復実行できるComfyUIの操作基盤として説明している。ローカル環境を主な対象とし、リモート環境やComfy Cloudにも接続できるとしている。

## 依存関係

- ComfyUIが必要。READMEの導入例はNode.js 22.14以降の22系、または24以降を示し、MCPサーバーはnpxから起動する。利用するLLMや生成モデルは選択したプロバイダーとComfyUI環境に依存する。

## 実行条件

- READMEではmacOS、Linux、Windowsに対応し、ComfyUIのインストール先とポートを自動検出すると説明している。ローカルのほか、LAN、VPS、リバースプロキシ経由などのリモート接続も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIをインストールし、Claude Code設定のmcpServersにcommandをnpx、argsを["-y", "comfyui-mcp"]として登録する。ComfyUIを起動した状態で、例として「Generate an image of a sunset over mountains」と依頼する手順がREADMEにある。

## 変更履歴

- 2026-12-05: 初回登録
