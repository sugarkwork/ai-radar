---
name: "pi-debugger"
genre: "coding-agent"
url: "https://github.com/yiyabo/pi-debugger"
repo: "yiyabo/pi-debugger"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-11-17"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 69
archived: false
flags: ["unverified"]
risk_notes: "機能・対応言語・設定例はリポジトリREADMEの記載に基づきます。独立した実機検証は確認していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123672739886100489"]
fetched_at: "2026-12-25T16:36:08.213995+00:00"
---

# pi-debugger

## 出来ること

- Pi coding agent向けのDAPおよびV8 Inspectorパッケージです。READMEは、JavaScript/TypeScript、Python、Go、Rust、C/C++、Swift、Zig、.NET、Rubyで、変数、条件付きブレークポイント、コールスタック、watch式、メモリ、逆アセンブルを調べられると説明しています。`debug_probe`はスクリプトやテスト等を起動し、ブレークポイント到達時のローカル変数・スタック・watch式を取得するワンショット機能。`debugger`は起動・attach・ブレークポイント・ステップ実行・評価など24アクションを持つ複数セッション用コントローラーです。`/dap doctor`によるアダプター検出報告や、`runtime-debugging`エージェントスキルも含むと記載されています。

## 目的・背景

- 一時的な`print`/`console.log`の挿入やアダプター設定の手編集をせずに、Piから実行時状態を調べることを目的とする、とREADMEは説明しています。

## 依存関係

- READMEは実行時依存を「Pure Node.js built-ins + Pi host peer APIs」と記載しています。言語別アダプターにはDelve、debugpy、codelldb、lldb-dap、gdb、netcoredbg、rdbg等を自動検出するとあります。Pythonでは環境内のdebugpyを検出するか、README記載の`uv run --no-project --with debugpy`へフォールバックします。

## 実行条件

- Pi coding agent上で利用するパッケージです。READMEの対応対象はJavaScript/TypeScript、Python、Go、Rust、C/C++、Swift、Zig、.NET、Rubyです。Node.js/TypeScriptはNode.js組み込みWebSocketによるV8 Inspectorを使用すると記載されています。その他の言語では対応するデバッガーアダプターが必要となる場合があります。READMEには一律のNode.js/Piバージョン要件や各アダプターの最低バージョンは示されていません。

対応言語: README記載のデバッグ対象言語はJavaScript/TypeScript、Python、Go、Rust、C、C++、Swift、Zig、.NET、Ruby。これはデバッグ対象言語であり、自然言語の入出力対応を示すものではない。（出典: https://github.com/yiyabo/pi-debugger）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGitHubからの導入例は`pi install git:github.com/yiyabo/pi-debugger`です。Pi内で`/dap doctor`を実行すると、README記載では検出された言語アダプターを確認できます。独自DAPアダプターを設定する場合は`.pi/dap.json`または`~/.pi/agent/dap.json`に設定し、`command`、`args`、`transport`、`languages`、`fileExtensions`などを指定する例が掲載されています。

## 変更履歴

- 2026-12-25: 初回登録
