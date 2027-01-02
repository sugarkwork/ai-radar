---
name: "Whippoorwill"
genre: "mcp-server"
url: "https://github.com/lennykean/whippoorwill"
repo: "lennykean/whippoorwill"
license: "MIT"
stars: 4
language: "C#"
created: "2026-12-31"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 354
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:02:37.467496+00:00"
---

# Whippoorwill

## 出来ること

- Windowsの背景・カバー中・最小化されたアプリを対象に、MCPクライアント経由でAIエージェントから操作できます。複数エージェントは名前付きセッション、個別のプライベートクリップボード、色分けされたカーソルで並行利用できます。READMEではWin32、WinForms、Chromium/Electron、Avaloniaは一般に背景入力を受け付ける一方、WPFとTkは入力メッセージを無視するため読み取り専用と説明されています。ブラウザーは対象位置が覆われているとスクロールできず、`Ctrl+S`など多くのショートカットは物理キーボード状態を必要とします。

## 目的・背景

- 一般的なコンピューター操作ツールのようにマウスやキーボードを占有せず、利用者が作業を続けながらエージェントにデスクトップ操作をさせることを目的としています。操作前に対象へ鳥型カーソルが移動してリングで示し、他のウィンドウに覆われるとリングを破線にしてカーソルを薄くする、とREADMEは説明しています。

## 依存関係

- NuGetから実行する方法と.NETツールとして導入する方法には.NET 10 SDK以降が必要です。Windowsインストーラー版はnative AOTで、外部依存関係なしとREADMEに記載されています。

## 実行条件

- 64-bit Windows 10 version 2004以降。MCPクライアントに登録し、READMEのQuick startにあるNuGet実行、.NET global tool、またはWindowsインストーラーのいずれかで起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- NuGet経由なら.NET 10 SDK以降を用意し、Claude Codeでは `claude mcp add -s user whippoorwill -- cmd /c dnx Whippoorwill --yes mcp` を実行します。他のMCPクライアントでは、サーバー設定のcommandを `cmd`、argsを `["/c", "dnx", "Whippoorwill", "--yes", "mcp"]` にします。インストール後にMCPクライアントを再起動するとサーバーを認識します。

## 変更履歴

- 2027-01-02: 初回登録
