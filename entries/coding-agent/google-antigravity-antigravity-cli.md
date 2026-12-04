---
name: "Antigravity CLI"
genre: "coding-agent"
url: "https://github.com/google-antigravity/antigravity-cli"
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できず、Interactions dataの収集・利用について記載がある。収集を設定からオプトアウトできるとの説明だが、詳細な条件は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "google-antigravity/antigravity-cli"
stars: 3424
forks: 302
open_issues: 1466
size_kb: 28741
language: "unknown"
created: "2026-05-13"
updated: "2026-12-02"
archived: false
license: "unknown"
commits_30d: 27
commits_90d: 68
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:15:35.645326+00:00"
---

# Antigravity CLI

## 出来ること

- READMEの説明では、コードベースを理解し、許可を得て編集し、コマンドを実行するターミナル向けCLI。複数ステップの推論、複数ファイル編集、ツール呼び出し、履歴の保持を挙げている。これらはREADME記載の機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEでは、Antigravity 2.0の中核機能をターミナルで使えるようにし、キーボード中心の作業やリモートSSHセッション向けに最適化したと説明している。

## 依存関係

- READMEに依存関係の記載はない。

## 実行条件

- README記載の対応環境はmacOS、Linux、Windows。認証はシステムのキーリングを使い、アクティブなセッションがなければGoogle Sign-Inに移る。SSHセッションでは、ローカルで認証を完了するためのURLを表示すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、macOS/Linuxでは `curl -fsSL https://antigravity.google/cli/install.sh | bash`、Windows PowerShellでは `irm https://antigravity.google/cli/install.ps1 | iex` でインストールし、`agy` を実行する。

## 変更履歴

- 2026-12-04: 初回登録
