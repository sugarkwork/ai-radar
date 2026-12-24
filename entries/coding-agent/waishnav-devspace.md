---
name: "DevSpace"
genre: "coding-agent"
url: "https://github.com/Waishnav/devspace"
repo: "Waishnav/devspace"
flags: ["unverified"]
risk_notes: "投稿の「ChatGPTとCodexの枠が別計算され、無料で約2倍使える」という説明はREADMEで裏付けられていない。第三者へのデータ送信がないという投稿の断定も確認できない。READMEによると、接続先MCPホストは許可したフォルダ内で読み書きやシェルコマンド実行ができるため、接続先とトンネルの扱いに注意が必要。"
stars: 5618
forks: 642
open_issues: 55
size_kb: 22436
language: "TypeScript"
created: "2026-06-14"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2123139427719364848"]
fetched_at: "2026-12-24T07:27:36.857901+00:00"
---

# DevSpace

## 出来ること

- 公式READMEでは、ChatGPTやClaudeなどのMCPホストから許可したローカルプロジェクトをワークスペースとして開き、ファイルの読み書き・検索、シェルコマンド実行、Git worktreeの利用、変更差分のレビューができると説明されている。また、Codex、Claude Code、OpenCodeなどのエージェントをサブエージェントとして実行し、作業を委譲できる。

## 目的・背景

- READMEは、利用者が選んだAIをオーケストレーターとして保ち、ローカルのコーディングエージェント間で作業を委譲するための仕組みとして説明している。DevSpace独自のエージェントループは実行せず、DevSpaceサービスもなく、ローカルで利用者の認証情報を使うとしている。

## 依存関係

- 導入にはNode.js（互換範囲は>=22.19 <27）、npm、Git、Bashが必要。WindowsではGit Bash、WSL、MSYS2、Cygwin Bashのいずれかが必要とREADMEに記載されている。MCPホストから接続する場合は、Cloudflare Tunnel、ngrok、Pinggy、Tailscale Funnel、またはHTTPSリバースプロキシを別途用意する。

## 実行条件

- Linux、macOS、Windows環境に対応し、WindowsはBash互換シェルが必要。MCPホスト接続ではトンネルを起動してから`devspace serve`を実行し、公開URLの`/mcp`をホスト側のコネクターに登録する。ホスト接続時にはOwnerパスワード承認ページが開き、パスワードは`~/.devspace/auth.json`に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/macOS/WSLでは`curl -fsSL https://devspace.run/install | sh`、WindowsではGit Bashを用意してPowerShellインストーラーを実行する。インストール後に`devspace init`を実行する。MCPホスト接続を設定する場合は、トンネルと公開URLを用意し、`devspace init --public-url https://your-tunnel.example.com --roots ~/work`で初期設定してから`devspace serve`を起動し、公開URLの`/mcp`をホストに登録する。エージェント委譲のみなら、`devspace agents skill --install <claude-code|codex|opencode|agents>`でスキルを導入し、`devspace agents run codex "Review the staged diff for correctness"`のように実行する。

## 変更履歴

- 2026-12-24: 初回登録
