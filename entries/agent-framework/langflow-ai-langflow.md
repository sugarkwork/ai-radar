---
name: "Langflow"
genre: "agent-framework"
url: "https://github.com/langflow-ai/langflow"
repo: "langflow-ai/langflow"
stars: 157406
forks: 10533
open_issues: 1573
size_kb: 1842994
language: "Python"
created: "2023-02-08"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134882808057524531"]
fetched_at: "2026-12-21T13:35:28.724680+00:00"
---

# Langflow

## 出来ること

- 公式READMEによると、GUIでAIワークフローを構築し、対話型プレイグラウンドで段階的にテストできる。複数エージェントの連携、Pythonによるコンポーネントのカスタマイズ、API・MCPサーバーとしての公開、JSONのエクスポートに対応する。

## 目的・背景

- AIエージェントやワークフローを視覚的に設計し、既存アプリケーションから利用できる形で展開するための開発基盤。

## 依存関係

- ローカルインストールにはPython 3.11〜3.14とuv（推奨）を使用する。Desktop版は依存関係を同梱。Docker方式ではDockerを使用する。

## 実行条件

- Desktop版はWindowsとmacOS向け。公式リリースでは自動ログインが既定で無効のため、起動前にLANGFLOW_SUPERUSER_PASSWORDを設定する。開発ブランチでは自動ログインが既定で有効とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pythonとuvを用意し、新しいディレクトリで `uv pip install langflow -U` を実行する。
2. LANGFLOW_SUPERUSER_PASSWORDを設定する。
3. `uv run langflow run` で起動する。
4. ユーザー名langflow（変更した場合は設定したユーザー名）と設定したパスワードでログインする。

## 変更履歴

- 2026-12-22: 初回登録
