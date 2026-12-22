---
name: "Peekaboo"
genre: "agent-framework"
url: "https://github.com/openclaw/Peekaboo"
repo: "openclaw/Peekaboo"
license: "MIT"
stars: 5654
language: "Swift"
created: "2025-05-22"
updated: "2026-12-21"
forks: 435
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 652071
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134287893732462638"]
fetched_at: "2026-12-21T19:27:39.045676+00:00"
---

# Peekaboo

## 出来ること

- macOS向けCLIおよびメニューバーアプリ。画面キャプチャ、アクセシビリティ情報の検査、ネイティブUIの自動操作を提供する。エージェント実行やMCPクライアントへのツール提供にも対応する。

## 目的・背景

- 画面を観察してUI要素を選び、操作するmacOS自動化ツール。READMEはCodexなどのMCPクライアントへの接続方法を案内している。

## 依存関係

- CLIとアプリのリリース版はmacOS 15以降が必要。npm経由のMCPパッケージはNode.js 22以降が必要。エージェント実行には設定済みのモデルプロバイダーが必要。

## 実行条件

- 画面キャプチャにはScreen Recording権限、UI検査と操作にはAccessibility権限が必要。合成入力には追加権限が使われる場合があり、詳細は公式の権限ガイドを参照。ソースビルドにはmacOS 15以降、Swift 6.2以降、Node.js 22以降とリポジトリのサブモジュールが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HomebrewでCLIを導入する場合は `brew install openclaw/tap/peekaboo`。権限状態を確認して画面を撮影する例は `peekaboo permissions status`、続けて `peekaboo see --no-elements --mode screen --path /tmp/peekaboo-screen.png`。Safariの操作例では `peekaboo window list --app Safari --json` で対象のwindow_idを確認し、`peekaboo click "Address and search bar" --app Safari --window-id 12345`、`peekaboo type "github.com/openclaw/Peekaboo" --app Safari --window-id 12345`、`peekaboo press Return --app Safari --window-id 12345` の順に実行する。

## 変更履歴

- 2026-12-22: 初回登録
