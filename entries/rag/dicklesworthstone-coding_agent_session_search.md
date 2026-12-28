---
name: "coding-agent-search (cass)"
genre: "rag"
url: "https://github.com/Dicklesworthstone/coding_agent_session_search"
repo: "Dicklesworthstone/coding_agent_session_search"
license: "unknown"
stars: 1380
language: "Rust"
created: "2025-11-21"
updated: "2026-12-28"
forks: 163
open_issues: 27
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 603312
archived: false
flags: ["unverified"]
risk_notes: "READMEのバッジは「MIT+OpenAI/Anthropic Rider」と記載されていますが、提供されたREADME本文ではライセンス条項の詳細を確認できず、API上のライセンス値もunknownです。利用条件は要確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137417177506709747"]
fetched_at: "2026-12-28T23:43:20.489682+00:00"
---

# coding-agent-search (cass)

## 出来ること

- 複数のコーディングエージェントのローカル履歴を一つの検索可能なタイムラインにまとめ、TUIと検索コマンドから参照できます。READMEは lexical 検索を高速な基本経路、hybrid 検索を既定の検索意図として説明しています。意味検索用モデルは明示的にインストールした場合に使われ、未導入時は lexical のみで検索します。

## 目的・背景

- エージェントごとに分散したローカルのコーディング履歴を横断して検索するためのツールです。READMEはSQLiteを会話・メッセージの正本とし、検索用の派生データはSQLiteから再構築できると説明しています。

## 依存関係

- READMEのバッジはRust pinned nightlyと記載しています。意味検索モデルは任意で、`cass models install`を明示的に実行した場合に取得します。

## 実行条件

- READMEはLinux、macOS、Windowsを掲げています。Homebrewの事前ビルド配布はLinuxとApple Silicon macOS向けで、Intel macOSではインストールスクリプトに`--from-source`を付けるよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のLinux/macOS向け例：`curl -fsSL "https://raw.githubusercontent.com/Dicklesworthstone/coding_agent_session_search/main/install.sh?$(date +%s)" | bash -s -- --easy-mode --verify`。インストール後は`cass search "performance regression" --mode lexical --no-maintenance --robot --robot-meta --limit 5`のように検索できます。READMEはエージェント環境では対話TUIを開く裸の`cass`を実行せず、`--robot`または`--json`を使うよう案内しています。

## 変更履歴

- 2026-12-28: 初回登録
