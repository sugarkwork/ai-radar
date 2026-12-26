---
name: "AI-DLC Workflows"
genre: "agent-framework"
url: "https://github.com/awslabs/aidlc-workflows"
repo: "awslabs/aidlc-workflows"
license: "MIT-0"
stars: 7491
language: "TypeScript"
created: "2025-11-13"
updated: "2026-12-26"
forks: 1304
open_issues: 444
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 222086
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は3フェーズとするが、READMEは5フェーズと記載。また投稿はAmazon Q Developer対応を述べるが、READMEの対応ハーネス一覧にはAmazon Q Developerがない。 投稿ではAmazon Q Developer対応と説明しているが、確認したREADMEの対応ハーネス一覧にAmazon Q Developerは記載されていない。対応の有無はREADMEだけでは確認できない。投稿の「3 phases」はREADMEの「5 phases」と異なる。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136785344695611673"]
fetched_at: "2026-12-26T15:48:04.232887+00:00"
---

# AI-DLC Workflows

## 出来ること

- READMEによると、AI-DLCはAIコーディング支援ツール上で、要件・判断・実装・テスト・運用をつなぐ構造化されたソフトウェア開発ワークフローを実行する。READMEは5フェーズ、33ステージ、14エージェント、11のワークフロープロファイル、承認ゲート、監査履歴と永続状態を説明している。対応ハーネスとしてClaude Code、Kiro、Codex CLI、Cursor、opencode、GitHub Copilotを掲載している。

## 目的・背景

- READMEは、プロジェクトが大きくなるにつれて場当たり的なAIコーディングではコンテキストが失われる問題に対し、要件から運用までを監査可能なライフサイクルとしてつなぐ目的を説明している。これはREADME上の説明であり、効果の独立検証は確認していない。

## 依存関係

- ネイティブインストールではBunやNode.jsのインストールは不要とREADMEに記載されている。手動コピー方式ではBunが必要。プロバイダー設定は利用するハーネス側に依存すると説明されている。

## 実行条件

- README記載の対応環境はmacOS、Linux、WSL、Windows PowerShell。対応ハーネスごとに必要バージョンの記載があるため、利用するハーネスのREADME表を確認する。プロジェクトルートで `aidlc config --harness <harness>` を実行して設定し、設定したハーネスからワークフローを開始する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、macOS/Linux/WSLは公式インストーラーを実行し、WindowsはPowerShell用インストーラーを実行する。その後、プロジェクトルートで `aidlc config --harness codex` など利用ハーネスを指定して設定し、Claude Code等では `/aidlc`、Codex CLIでは `$aidlc` と作業内容を入力する。インストールコマンドや手順はREADME掲載内容の要約であり、ここでは実行していない。

## 変更履歴

- 2026-12-26: 初回登録
