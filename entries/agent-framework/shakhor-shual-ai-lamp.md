---
name: "AI-Lamp"
genre: "agent-framework"
url: "https://github.com/shakhor-shual/ai-lamp"
repo: "shakhor-shual/ai-lamp"
license: "GPL-3.0"
stars: 3
language: "Kotlin"
created: "2026-11-23"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 61
size_kb: 166218
archived: false
flags: ["unverified"]
risk_notes: "Linux AppImageとWindowsインストーラーはREADME上でテストビルドとされている。音声会話などの機能はREADMEの説明に基づき、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130619684038774880"]
fetched_at: "2026-12-28T14:32:19.597679+00:00"
---

# AI-Lamp

## 出来ること

- NanoBotのチャットUI、ローカルまたはクラウドモデルへの接続設定、エージェントのプロフィール・プロンプト・メモリ・チャット履歴の管理に対応するとREADMEに記載。Androidでは音声会話と外部接続も説明されている。AndroidとPC間ではアーカイブまたはローカルネットワーク経由でエージェントを移行できるとされる。

## 目的・背景

- NanoBotエージェントシステムをAndroid、Linux、Windowsで利用するアプリとしてREADMEに説明されている。エージェントを端末上で動かし、利用者が選んだローカルまたはクラウドモデルへ接続する。

## 依存関係

- 配布パッケージにはNanoBotが含まれ、別途NanoBotやPythonをインストールする必要はないとREADMEに記載。Windows版はMicrosoft Edge WebView2 Runtimeを使用する。Linuxのソース実行にはPython 3.12とuvが必要。

## 実行条件

- Androidは7.0以降、ARM64またはARMv7。Linuxデスクトップはx86_64、Windowsデスクトップはx64。READMEではLinux AppImageとWindowsインストーラーをテストビルドとして案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Androidは端末のAndroidシステムに合う署名済みAPKをGitHub Releasesから選び、インストール後に初回セットアップウィザードでモデル接続または既存エージェントの復元を行う。ARM64端末でも32-bit AndroidならARMv7 APKを選ぶ。LinuxのAppImageは実行権限を付けて起動し、FUSEがない場合は`--appimage-extract-and-run`を使う。Windowsはx64セットアップEXEを実行してインストールする。ソースからAndroid版をビルドする場合はJDK 17、ARM64向けPython 3.12またはARMv7向けPython 3.11、Node.js 22、zip、Android SDK platform 34が必要。

## 変更履歴

- 2026-12-28: 初回登録
