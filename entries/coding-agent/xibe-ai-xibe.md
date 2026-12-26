---
name: "xibe"
genre: "coding-agent"
url: "https://github.com/xibe-ai/xibe"
repo: "xibe-ai/xibe"
license: "MIT"
stars: 584
language: "C++"
created: "2026-04-17"
updated: "2026-12-25"
forks: 37
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 64642
archived: false
flags: ["unverified"]
risk_notes: "起動時間・メモリ等のベンチマークはREADMEに記載されたプロジェクト側の測定結果です。独立した追試結果としては扱っていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2136414801899221189"]
fetched_at: "2026-12-26T02:32:02.678326+00:00"
---

# xibe

## 出来ること

- ターミナルで動くコーディングエージェント用ハーネス。Claude、ChatGPT、GitHub Copilot、Kimiのサブスクリプション、APIキー対応プロバイダー、Ollama経由のローカルモデルを利用でき、会話途中のモデル切り替えにも対応するとREADMEにあります。シェル実行のサンドボックス、コード検索などのローカル検索、Skills、MCPサーバー、ACP、スクリプト・CI向けの実行機能も記載されています。

## 目的・背景

- READMEでは、モデルの周辺にあるツール、サンドボックス、コンテキスト管理、モデル選択、操作インターフェースを担う「agent harness」と説明されています。C++26で書かれた単一の静的バイナリとして配布するとしています。

## 依存関係

- READMEはNode.js、Python、Electronやnpm installを必要としないと説明しています。意味検索を追加する場合はOllamaで埋め込みモデルを取得する手順が記載されています。

## 実行条件

- READMEに記載された対応OSはLinux、macOS、Windowsです。Linux・macOSはシェルのインストールコマンド、WindowsはPowerShellのコマンドが案内されています。モデル利用には、対応サブスクリプションへのサインイン、APIキー、またはOllamaのローカルモデルのいずれかを選ぶ説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxまたはmacOSでは `curl -fsSL https://xibe.ai/install.sh | sh`、WindowsではPowerShellで `irm https://xibe.ai/install.ps1 | iex` を実行します。プロジェクトディレクトリへ移動して `xibe` を起動し、初回にモデル接続方法を選びます。README掲載のインストールコマンドはリモートスクリプトを実行する形式です。

## 変更履歴

- 2026-12-26: 初回登録
