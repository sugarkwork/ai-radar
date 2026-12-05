---
name: "Prime Agent"
genre: "coding-agent"
url: "https://github.com/PrimeIntellect-ai/prime-agent"
repo: "PrimeIntellect-ai/prime-agent"
stars: 22881
forks: 2531
open_issues: 42
size_kb: 124802
language: "Rust"
created: "2026-05-08"
updated: "2026-11-22"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119620742228709507"]
fetched_at: "2026-11-22T16:36:44.559108+00:00"
---

# Prime Agent

> 出典の確認日時: 2026-11-22 16:36 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 一般的な作業や長時間の作業向けのオープンソースのコーディング・リサーチエージェント。永続Python REPLをモデルの組み込みツールとして使い、コード経由でファイル操作、シェルコマンド、ツール、サブエージェント、コンテキスト管理を行う。子エージェントの並列・バックグラウンド実行、セッションをまたぐ状態の保持、補助ハーネス状態の証拠に基づく更新機能をREADMEで説明している。

## 目的・背景

- READMEでは、Recursive Language Model（RLM）とContinual Harnessを中核概念としている。コンテキストを変数として扱い、永続REPL内でツールや再帰的なサブエージェント呼び出しを行う設計。補助プロンプト、メモリ、スキル説明、サブエージェント仕様を保存し、既定ではセッション内で小さく証拠に基づいて更新できるとしている。効果はREADMEの機能説明に基づくもので、独立した評価結果はここでは確認していない。

## 依存関係

- READMEには実行時のパッケージ依存一覧や必要バージョンの記載がない。

## 実行条件

- リポジトリまたは対象プロジェクトのディレクトリで`prime-agent`を起動する。初回起動時に`/login`でサブスクリプションまたはAPIキーのプロバイダーを選ぶ。READMEによると、エージェントは現在のディレクトリでコマンドを実行し、ファイルを変更できる。モデル生成Pythonやプロジェクトコマンドはユーザー権限で実行され、ワーカーやカーネルの分離はセキュリティサンドボックスではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは、macOS/Linuxでは`curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh | sh`、Windows PowerShellでは`irm https://app.primeintellect.ai/prime-agent/install.ps1 | iex`。導入後、作業対象ディレクトリに移動して`prime-agent`を起動し、初回に`/login`を実行する。READMEはWindows版インストーラーについて、最新安定版のWindows x64ビルドをダウンロードしチェックサムを検証すると説明している。

## 変更履歴

- 2026-12-05: 初回登録
