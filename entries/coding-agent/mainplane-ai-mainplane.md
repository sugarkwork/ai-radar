---
name: "Mainplane"
genre: "coding-agent"
url: "https://github.com/mainplane-ai/mainplane"
repo: "mainplane-ai/mainplane"
license: "MIT"
stars: 1079
language: "Go"
created: "2026-09-10"
updated: "2026-12-25"
forks: 70
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3616
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132751721319575917"]
fetched_at: "2026-12-26T10:29:23.676794+00:00"
---

# Mainplane

## 出来ること

- Mainplaneは、複数のマシンでエージェントを動かし、プロジェクト、エージェント、ダッシュボードを端末・ブラウザー・スマートフォンから扱うためのハーネスです。READMEでは、Mac・Windows・Linuxのマシンをワーカーとして接続し、共有メモリやファイルを使えること、内蔵WireGuardネットワークによりTailscaleなしで接続できることを説明しています。これらはREADMEに記されたプロジェクトの機能説明で、独立した動作検証ではありません。

## 目的・背景

- READMEは、エージェントを自分のマシン上で動かし、複数マシンにまたがる作業やスマートフォンからのアクセスをまとめる用途として紹介しています。Claude Code、Codex、OpenCode Goのサブスクリプション、APIキー、またはローカルモデルを利用できると説明しています。外部LLMプロバイダーにはリクエストが送られます。

## 依存関係

- READMEの提示範囲に、個別のソフトウェア依存関係やバージョン一覧はありません。プロバイダー接続が必要で、READMEはサブスクリプションまたはAPIキー等の利用方法を案内しています。

## 実行条件

- READMEはLinux・macOS向けのシェルインストールとWindows向けのPowerShellインストールを案内しています。Linux/macOSではインストーラーがsudoを求め、WindowsではUACを求めると記載されています。サーバー1台だけでも利用でき、追加のマシンをワーカーとして接続できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サーバーにLinux/macOSでは `curl -fsSL https://mainplane.ai/install | sh -s -- server`、Windowsでは `& ([scriptblock]::Create((irm https://mainplane.ai/install.ps1))) server` を実行します。表示されたワーカー用インストールコマンドを各ワーカーで実行し、続けてプロバイダーを接続します。READMEは、サーバーがWeb UIリンクとQRコードを表示し、ワーカーが1分以内に参加すると説明しています。実行時の挙動は独立検証していません。

## 変更履歴

- 2026-12-26: 初回登録
