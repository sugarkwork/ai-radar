---
name: "Open Reality"
genre: "mcp-server"
url: "https://github.com/reality-opened/openreality"
repo: "reality-opened/openreality"
license: "BSD-2-Clause"
stars: 711
language: "Python"
created: "2026-09-01"
updated: "2026-11-18"
forks: 13
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 39858
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文はMCPツール数を42としている。README内でもUtilities表とリポジトリ索引は42とする一方、バッジと技術詳細図は41としており、数が一致しない。 MCPツール数はREADME内で41と42の両方が記載されており、確定できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135099318243864643"]
fetched_at: "2026-12-21T23:02:20.568381+00:00"
---

# Open Reality

## 出来ること

- 公式READMEでは、スマートフォン動画から永続的な3Dシーンを作り、MCP経由でシーン内の計測、経路計画、ロボット学習用データやシミュレーター向けのエクスポートなどを行う機能が説明されている。距離は実距離でキャリブレーションするまで相対値として扱うと説明されている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、AIエージェントからハードウェアや3Dシーンを扱うためのMCPサーバーとバックエンドとして紹介している。

## 依存関係

- READMEの導入例はNode.jsのnpx経由でMCPサーバーを起動する。セルフホスト手順にはPythonサーバー、またはModalの利用例がある。セルフホスト時に取得するVGGT-1BとVGGTコードは、READMEによると権利者のCC BY-NC 4.0条件で非商用利用に限られる。

## 実行条件

- README記載の最短導入例はClaude CodeまたはCodexでMCPサーバーを登録し、その後にブラウザー経由で一度ログインする手順。セルフホストではGPUマシンまたはModalアカウントを使う例が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Claude Codeは `claude mcp add openreality -- npx -y openreality-mcp serve`、Codexは `codex mcp add openreality -- npx -y openreality-mcp serve` を実行する。続けて `npx -y openreality-mcp login` でログインし、スマートフォンで撮影した動画をサービスに送るか、アシスタントに動画ファイルのアップロードを依頼する。

## 変更履歴

- 2026-12-22: 初回登録
