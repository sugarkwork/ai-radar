---
name: "Microsandbox"
genre: "agent-framework"
url: "https://github.com/superradcompany/microsandbox"
repo: "superradcompany/microsandbox"
license: "Apache-2.0"
stars: 9619
language: "Rust"
created: "2024-10-03"
updated: "2026-12-24"
forks: 600
open_issues: 268
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1642361
archived: false
flags: ["unverified"]
risk_notes: "READMEではベータ版とされ、破壊的変更・未実装機能・不安定な箇所があり得る。分離性能や起動時間などの効果はREADME上の説明で、独立した実測ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137306709899272701"]
fetched_at: "2026-12-27T23:41:32.896399+00:00"
---

# Microsandbox

## 出来ること

- 未信頼ワークロード（AIエージェント、ユーザーコード、プラグイン、CIジョブ等）をローカルmicroVM内で実行する。CLIでコマンド実行、名前付きサンドボックスの作成・操作、実行中サンドボックスのfork、スナップショットの保存・復元、OCIイメージやボリュームの管理を行える。

## 目的・背景

- AIエージェントなどが生成・実行するコードを、ホスト環境から隔離した実行環境で動かす用途をREADMEは掲げている。ハードウェアレベルの分離や100ミリ秒未満の平均起動時間もREADMEの説明だが、独立した実測結果は確認していない。

## 依存関係

- README記載の実行条件は、macOSではApple Silicon、LinuxではKVM有効、WindowsではWHP有効。CLIはシェルインストーラーのほかHomebrew、npm、uv、Cargoで導入できる。SDKはTypeScript、Rust、Python、Go向けの導入例がある。

## 実行条件

- macOSはApple Silicon、LinuxはKVM有効、WindowsはWHP有効。READMEではベータソフトウェアとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：macOS/Linuxでは `curl -fsSL https://install.microsandbox.dev | sh`、Windowsでは `irm https://install.microsandbox.dev/windows | iex` でCLIを導入し、`msb run ubuntu` でサンドボックスを起動する。

## 変更履歴

- 2026-12-27: 初回登録
