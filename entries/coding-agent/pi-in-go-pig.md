---
name: "PiG"
genre: "coding-agent"
url: "https://github.com/Pi-in-Go/PiG"
repo: "Pi-in-Go/PiG"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はPiGが上流TypeScriptコードベースの特性に追随すると述べるが、READMEは固定したPi 1.10.0を参照先とし、上流のすべての変更が移植済みとは主張しないとしている。投稿の追随表現を、全機能の移植済みという意味には扱えない。 READMEはPiGをpre-stableの0.xリリースと説明し、Windows対応はpreviewとしています。投稿の「上流TypeScriptコードベースの特性に追随」という説明は、READMEが「上流の変更をすべて移植済みとは主張しない」としている点と範囲が異なります。README記載の現在の対象範囲と制約を本文に反映しています。"
stars: 986
forks: 87
open_issues: 54
size_kb: 1559789
language: "Go"
created: "2026-09-17"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134906930493624721"]
fetched_at: "2026-12-21T16:51:50.581882+00:00"
---

# PiG

## 出来ること

- READMEによると、PiGはPiをGoで再構築したターミナル向けコーディングエージェントです。PiのTypeScript拡張を互換ランタイムで実行でき、Go、Rust、Python、Common Lispで拡張を作成し、拡張・スキル・プロンプトをPiglet実行ファイルにまとめられると説明されています。READMEは、PiGが公式Piリリースではなく、Piメンテナーの承認を受けたものでもないと明記しています。

## 目的・背景

- READMEは、Piの挙動を参照実装にして互換性を保つ独立プロジェクトと説明しています。Pi 1.10.0を参照バージョンに固定していますが、上流のすべての変更が移植済みという意味ではないとしています。

## 依存関係

- READMEによると、基本のPiGバイナリはNode.jsなしで動作します。PiのTypeScript拡張を使う場合はNode.js 22.13以降が必要です。

## 実行条件

- READMEに記載された導入対象はmacOS、Linux、Android（Termux、arm64）、Windows、npm対応プラットフォーム、Go、Nixです。Windows対応はpreviewとされています。プロバイダーへの接続には対話式の`/login`またはプロバイダーのAPIキー設定を使うとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順です。導入後、作業対象ディレクトリで`pig`を起動します。macOS/Linux/Termuxでは`curl -fsSL https://pi-in-go.dev/install.sh | sh`、Windows PowerShellでは`irm https://pi-in-go.dev/install.ps1 | iex`、npmでは`npm install -g @pi-in-go/pig`、Goでは`go install github.com/Pi-in-Go/PiG/cmd/pig@latest`、Nixでは`nix run github:Pi-in-Go/PiG`を使います。起動例は`cd /path/to/project`に続けて`pig`です。接続設定は起動後に`/login`を実行するか、プロバイダーのAPIキーを設定します。

## 変更履歴

- 2026-12-22: 初回登録
