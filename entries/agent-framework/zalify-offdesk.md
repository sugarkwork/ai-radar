---
name: "Offdesk"
genre: "agent-framework"
url: "https://github.com/zalify/offdesk"
repo: "zalify/offdesk"
license: "MIT"
stars: 434
language: "Rust"
created: "2026-03-15"
updated: "2026-12-27"
forks: 122
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 78161
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2137038764048588943"]
fetched_at: "2026-12-27T19:29:21.657307+00:00"
---

# Offdesk

## 出来ること

- READMEによると、手元のClaude Code、Codex、Antigravityを実行エンジンとして、役割・ルール・記憶を持つエージェントを運用できます。エージェント間の引き継ぎには受け手と完了条件を設定でき、受け手が証拠を添えて返した作業を依頼者が確認します。文書・表・キャンバスはHub上で版、コメント、リンクを付けて管理できます。

## 目的・背景

- READMEでは、エージェントチームを自分のコンピューター上で動かし、既に導入・ログイン済みのコーディングCLIを利用する設計と説明しています。会話記録はエージェントが動くマシン上にあり、そのマシンがオフラインの間は利用できないとしています。

## 依存関係

- README記載のエンジンはClaude Code、Codex、Antigravityです。macOS・Linuxではtmux、WindowsではOffdesk独自のPTYデーモンとConPTYを使うと説明されています。LinuxのHubにはtmuxが必要です。

## 実行条件

- READMEはmacOS、Windows、Linux向けのデスクトップアプリと、NAS・VPSなどヘッドレス環境向けのインストーラーを案内しています。WindowsのPowerShellインストーラーはWindows 10 1809以降およびWindows 11向けで、WSL不要と記載されています。ローカルネットワークではアカウント不要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのヘッドレス環境向け手順では、macOSまたはLinuxで `curl -fsSL https://offdesk.so/install | sh`、Windowsで `irm https://offdesk.so/install.ps1 | iex` を実行します。インストーラーがHub、node、CLIを導入してサービスとして起動し、サインインリンクとQRコードを表示するとREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
