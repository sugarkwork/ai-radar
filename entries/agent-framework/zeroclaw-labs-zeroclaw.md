---
name: "ZeroClaw"
genre: "agent-framework"
url: "https://github.com/zeroclaw-labs/zeroclaw"
repo: "zeroclaw-labs/zeroclaw"
license: "Apache-2.0"
stars: 33880
language: "Rust"
created: "2026-02-13"
updated: "2026-12-22"
forks: 5111
open_issues: 1067
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 422030
archived: false
flags: ["unverified"]
risk_notes: "対応言語（日本語を含む）の範囲、各プロバイダーやチャネルの利用条件、および記載された機能・手順の実用性は、このREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134154108278112302"]
fetched_at: "2026-12-22T12:05:52.462132+00:00"
---

# ZeroClaw

## 出来ること

- 公式READMEは、ZeroClawを設定して実行する単一のRustバイナリのエージェントランタイムと説明している。Anthropic、OpenAI、Ollamaなど約20のLLMプロバイダー、Discord・Telegram・Matrix・メール・音声・Webhook・CLIなど30以上のチャネル、shell・browser・HTTP・hardware・MCPサーバーなどのツールを挙げる。README記載の機能説明であり、個別の構成での動作は未確認。

## 目的・背景

- READMEが掲げる方針は、エージェント、データ、実行マシンを利用者が管理すること。

## 依存関係

- READMEはRust製と記載している。記載されたUnixインストール手順はシェルから公式リポジトリのinstall.shを実行し、その後zeroclaw quickstartを実行する。個別環境で必要となる依存関係の全容は、このREADME抜粋からは確認できない。

## 実行条件

- READMEにはUnix向けのインストール例と、WindowsではRust不要のビルド済みバイナリ手順への案内がある。Quickstart例はプロバイダー選択と設定作成を行い、zeroclaw agent -a <alias>で対話を開始する。OS別の詳細条件はリンク先ガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのUnix例: `curl -fsSL https://raw.githubusercontent.com/zeroclaw-labs/zeroclaw/master/install.sh | sh` を実行し、続けて `"${CARGO_HOME:-$HOME/.cargo}/bin/zeroclaw" quickstart` を実行する。READMEはQuickstartをプロバイダー選択と設定作成の一括セットアップとして案内している。

## 変更履歴

- 2026-12-22: 初回登録
