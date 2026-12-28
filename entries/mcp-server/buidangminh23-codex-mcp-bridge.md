---
name: "codex-mcp-bridge"
genre: "mcp-server"
url: "https://github.com/buidangminh23/codex-mcp-bridge"
repo: "buidangminh23/codex-mcp-bridge"
license: "MIT"
stars: 48
language: "JavaScript"
created: "2026-08-17"
updated: "2026-12-28"
forks: 13
open_issues: 1
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 9370
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xuliang198241/status/2137247138266399129"]
fetched_at: "2026-12-28T01:16:29.869059+00:00"
---

# codex-mcp-bridge

## 出来ること

- READMEでは、MCPを通じてClaude、Codex、Antigravity間で作業を送受信できると説明されています。各アプリを介した連携に加え、独立したCLIバックグラウンドワーカーや、複数コンピューター間のジョブ管理機能も記載されています。プロバイダーの利用枠やツール権限は引き続き適用されます。

## 目的・背景

- READMEは、異なるAIコーディングツール間で作業を受け渡し、バックグラウンドワーカーや複数コンピューターを使って連携する用途を示しています。これらの機能や挙動はREADME上の説明であり、独立した実機評価は確認していません。

## 依存関係

- npmパッケージの導入にはNode.js 22.13以上が必要です。Claude Codeと`agy`をワーカーに使う場合は、それぞれ別途インストールと認証が必要とREADMEにあります。バックグラウンドワーカーは認証済みプロバイダー、稼働中のサービス、許可済みプロジェクトを必要とします。

## 実行条件

- READMEにはWindows、macOS、Linux対応とあり、ネイティブDesktop連携はWindowsとmacOS対応です。管理されたローカル接続ではWindows、macOS、Linuxのx64・arm64向けRust supervisorを使うと説明されています。Windowsでは端末コマンドに`.cmd`を付ける案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.13以上を用意し、README記載のコマンドを対話型端末で実行します。Windows PowerShellでは`npx.cmd -y @minhspark/codex-mcp-bridge@latest`、macOS・Linux・WSLでは`npx -y @minhspark/codex-mcp-bridge@latest`です。READMEによると、実行時にパッケージを導入してClaude/Codex/Antigravityの設定を適用し、バックグラウンドrelayを確認します。導入後は`codex-bridge-setup --check`と`worker-relay status`で設定とサービスを確認し、使用する各経路で応答を確認する手順が示されています。

## 変更履歴

- 2026-12-28: 初回登録
