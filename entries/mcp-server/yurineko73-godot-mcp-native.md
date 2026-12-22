---
name: "Godot MCP Native"
genre: "mcp-server"
url: "https://github.com/yurineko73/Godot-MCP-Native"
repo: "yurineko73/Godot-MCP-Native"
license: "MIT"
stars: 911
language: "GDScript"
created: "2026-05-04"
updated: "2026-12-22"
forks: 77
open_issues: 12
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 2954
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿のツール数155に対し、公式READMEは158（コア30＋追加128）と記載。 元投稿はツール数を155としていますが、確認したREADMEは158（コア30＋追加128）と記載しています。投稿の主張するコンテキスト消費の削減効果は独立検証されていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Maxdkhye/status/2134173768000197031"]
fetched_at: "2026-12-22T11:27:49.575967+00:00"
---

# Godot MCP Native

## 出来ること

- 公式READMEによると、Godot内で動作するMCPプラグインを通じ、AIアシスタントからスクリプト、シーン、ノード、リソースの読み取り・変更ができる。READMEはノードや信号、GDScript/C#、シーン、デバッグ、プロジェクト設定などのツールを挙げている。gdmcp CLIはドメイン別コマンドと追加ツールのオンデマンドなスキーマ取得に対応すると説明されている。

## 目的・背景

- READMEは、AIコーディングエージェントからGodotプロジェクトを自然言語経由で操作するためのMCPプラグインとして説明している。CLIについては、全ツールのスキーマを一度に読み込まず、必要に応じて発見・取得する方式として紹介している。コンテキスト消費が減るという効果は投稿者の説明であり、独立検証は確認していない。

## 依存関係

- READMEはプラグイン本体についてNode.js依存なしと記載している。Claude Desktop接続例ではmcp-remoteのインストールを案内している。

## 実行条件

- READMEの表示ではGodot 4.x対応。HTTPモードの既定ポートは9080で、既定ではIPv4/IPv6のloopbackのみで待ち受ける。GodotエディタのMCPドックからCLIを導入するか、GitHub Releasesから取得する方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI利用例は `gdmcp --json doctor`、`gdmcp --json scenes tree --depth 4`、`gdmcp --json scripts read res://player.gd --lines 1:200`。CLIはGodotエディタのMCPドックにあるCLI Toolsタブ、またはGitHub Releasesから導入する。プラグインを有効にして接続設定を行う手順もREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
