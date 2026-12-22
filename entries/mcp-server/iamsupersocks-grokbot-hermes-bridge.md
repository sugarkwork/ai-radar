---
name: "GrokBot ↔ Hermes Bridge"
genre: "mcp-server"
url: "https://github.com/iamsupersocks/grokbot-hermes-bridge"
repo: "iamsupersocks/grokbot-hermes-bridge"
stars: 12
forks: 2
open_issues: 0
size_kb: 286
language: "Python"
created: "2026-08-26"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134136723554570685"]
fetched_at: "2026-12-22T14:10:13.009490+00:00"
---

# GrokBot ↔ Hermes Bridge

## 出来ること

- Grok BotなどのMCPクライアントから、自分の環境で動くHermes Agentへ質問を送るセルフホスト型ゲートウェイ。hermes_askとhermes_statusを公開する。

## 目的・背景

- 会話を扱うクライアントとHermesの実行環境を接続する。HTTPSの公開口を通じてOAuthで接続を承認し、Hermesの応答を受け取る構成。

## 依存関係

- Python 3.11以降、動作するHermes CLIとホームディレクトリ、HTTPSリバースプロキシまたはトンネルが必要。クライアントはOAuth対応のStreamable HTTP MCPを使用する。

## 実行条件

- READMEの導入手順はLinuxまたはmacOS向け。ゲートウェイは127.0.0.1:8099にバインドし、HTTPSを前段に置く。.env.localに秘密値、公開URL、許可ホスト、Hermesの絶対パスを設定する。秘密値は公開・コミットしない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、内容を確認して ./scripts/install.sh を実行する。事前確認には ./scripts/install.sh --dry-run --non-interactive を使う。
2. .env.localのプレースホルダーを実環境の値に置換し、python3 scripts/doctor.py で設定を確認する。
3. 仮想環境と .env.local を読み込み、python -m hermes_gateway.mcp --host 127.0.0.1 --port 8099 を起動する。
4. HTTPSで /mcp に転送し、python scripts/configure_plugin.py https://mcp.example.com/mcp のURLを実際のものに置き換えて実行する。
5. プラグインを導入してクライアントを再起動し、接続承認画面で所有者コードを入力する。

## 変更履歴

- 2026-12-22: 初回登録
