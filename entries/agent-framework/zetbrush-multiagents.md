---
name: "multiagents"
genre: "agent-framework"
url: "https://github.com/zetbrush/multiagents"
repo: "zetbrush/multiagents"
license: "unknown"
stars: 52
language: "TypeScript"
created: "2026-03-25"
updated: "2026-12-01"
forks: 17
open_issues: 5
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 26
size_kb: 519
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みリポジトリ情報で unknown。READMEにもライセンス条件の記載がないため、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134576540054687844"]
fetched_at: "2026-12-21T03:58:55.935049+00:00"
---

# multiagents

## 出来ること

- 公式READMEは、Claude Code、Codex CLI、Antigravity CLI（旧Gemini CLIも条件付きで対応）をMCPベースで連携し、エージェント間の発見・メッセージング、役割割り当て、ファイル調整、タスク管理、レビュー、共有知識、セッション維持を行う仕組みとして説明している。ローカルのBroker Daemon、オーケストレーター、ダッシュボードも記載されている。これらはREADMEに記された機能で、独立した動作確認を示すものではない。

## 目的・背景

- 複数のコーディングエージェントをチームとして調整し、計画・実装・レビューなどを分担するためのオーケストレーション基盤。

## 依存関係

- READMEはMCP（Model Context Protocol）を基盤としていると説明する。セットアップ例ではBunを使ったグローバルインストールを案内している。その他の依存関係はここに提供されたREADMEの記載範囲では確認できない。

## 実行条件

- README記載では、Claude Code、Codex CLI、Antigravity CLIを連携対象とし、Claude Desktopなど他のMCPクライアントからオーケストレーターを実行する方法もある。CLIごとに設定ファイルが異なる。READMEはローカルのBroker Daemonがlocalhost:7899、Webダッシュボードがlocalhost:7900を使う構成を示す。必要なバージョンやOSの限定は記載範囲で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`bun install -g multiagents`でグローバルインストールし、`multiagents setup`でCLI検出・MCPサーバー設定・broker起動を行う。その後Claude Code、Codex、Antigravityのセッションを再起動してMCPツールを読み込み、`multiagents dashboard`で状態を確認する。アップグレードには`multiagents update`を使う。READMEはClaude Codeからチーム作成を依頼する例も示している。実用性・再現性は未確認。

## 変更履歴

- 2026-12-21: 初回登録
