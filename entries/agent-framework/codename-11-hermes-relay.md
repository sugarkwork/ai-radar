---
name: "Hermes-Relay"
genre: "agent-framework"
url: "https://github.com/Codename-11/hermes-relay"
repo: "Codename-11/hermes-relay"
license: "MIT"
stars: 487
language: "Kotlin"
created: "2026-04-05"
updated: "2026-12-21"
forks: 114
open_issues: 162
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 101992
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはCLIのセットアップ説明の途中で終わっており、CLIの詳細な実行条件や依存関係は確認できません。投稿の「任意のペア済みマシンで操作」はREADMEにも記載がありますが、同READMEでは操作に同意ゲートがあるとされています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131962346880770110"]
fetched_at: "2026-12-27T07:11:03.233993+00:00"
---

# Hermes-Relay

## 出来ること

- Hermes-Relayは、Hermesエージェントに接続するAndroidアプリとCLIを提供します。READMEによると、Androidアプリはストリーミングチャット、ハンズフリー音声、セッション、モデル・キー・スキル・プロファイルの管理に対応します。CLIはベータ版で、ペア済みのマシン上でファイル、ターミナル、検索、スクリーンショットを扱えるとされています。CLIの操作には同意ゲートがあります。

## 目的・背景

- エージェント本体は利用者のマシン上で動かし、Android端末から接続して利用する構成です。通常のAndroid利用ではHermes Dashboard/Gatewayを使い、RelayプラグインはTerminal/TUI、通知、デスクトップツールなどの追加機能に利用します。

## 依存関係

- 通常のAndroid接続にはHermesのDashboard/Gatewayが必要です。READMEではHermesをセットアップしてDashboardを起動し、端末から到達できるネットワーク上に置く手順を案内しています。追加機能にはHermes-Relayプラグインをインストールして有効化します。CLIの依存関係は添付READMEの確認範囲では不明です。

## 実行条件

- READMEのバッジにはAndroid 8.0以上とあります。Dashboardへの接続先として通常はhttp://<host>:9119を案内し、信頼できるLAN、Tailscale、またはHTTPSリバースプロキシを利用する構成を説明しています。Relayを使う場合、READMEは「--no-ssl」を信頼できるLANまたはVPN内に限るよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. AndroidアプリをGoogle PlayまたはGitHub Releasesから入手します。2. Hermesをセットアップ済みでなければ「hermes setup --portal」を実行し、「hermes dashboard」でDashboard/Gatewayを起動します。3. AndroidアプリでLAN上のHermesを検索するかDashboardアドレスを入力して接続します。4. 追加機能を使う場合は「hermes plugins install Codename-11/hermes-relay/plugin --enable」を実行し、「hermes relay doctor」「hermes relay start --no-ssl」で確認・起動します。「--no-ssl」は信頼できるLANまたはVPN内でのみ使うようREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
