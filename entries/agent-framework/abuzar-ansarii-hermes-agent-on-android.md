---
name: "Hermes Agent for Android (Termux)"
genre: "agent-framework"
url: "https://github.com/AbuZar-Ansarii/Hermes-Agent-On-Android"
repo: "AbuZar-Ansarii/Hermes-Agent-On-Android"
license: "unknown"
stars: 320
language: "Shell"
created: "2026-05-06"
updated: "2026-08-13"
forks: 71
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 86
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEにはMITライセンスのバッジがある一方、GitHub APIの取得値はlicense=unknown。対象リポジトリの実際のライセンス条件は確定できない。 READMEの推奨ワンライナーは別リポジトリ All-Agents のスクリプトを取得して実行する手順です。このスクリプトの内容と導入結果は未確認です。README記載の機能・性能・ローカル実行・オフライン動作等は独立検証されていません。GitHub API上のライセンスはunknownで、READMEのMITバッジとの整合は確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136673388483530923"]
fetched_at: "2026-12-26T07:02:53.973823+00:00"
---

# Hermes Agent for Android (Termux)

## 出来ること

- READMEは、Termuxを使ってAndroid端末にHermes Agentを導入し、対話起動やGateway起動を行う手順を案内しています。モデル選択、ファイル指定、セットアップなどのコマンド例も掲載されています。

## 目的・背景

- READMEは、Nous ResearchのHermes AgentをAndroid端末で使うための手順を案内しています。携帯端末で利用できることなどの利点はREADMEの説明であり、独立した検証結果ではありません。

## 依存関係

- READMEに記載された導入経路ではTermuxを使用し、手動手順ではgitもインストールします。導入後の例としてUbuntu環境へのproot-distroログインとvenvの有効化が記載されています。推奨ワンライナーが取得する別リポジトリのインストールスクリプトの依存関係は未確認です。

## 実行条件

- READMEの要件表はAndroid 11以上、ストレージ3GB以上、RAM 2GB以上、インターネット接続、最新のTermuxを最低条件として挙げています。推奨はAndroid 13/14/15、ストレージ5GB以上、RAM 4GB以上です。これらの要件はREADMEの記載で、実機では確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順は、Termuxで `curl -fsSL https://raw.githubusercontent.com/AbuZar-Ansarii/All-Agents/main/hermes_install.sh | bash` を実行し、導入後に `proot-distro login ubuntu`、続けて `hermes` を実行するものです。このワンライナーは別リポジトリのスクリプトを取得して実行します。スクリプトの内容や導入成功は未確認です。READMEには、リポジトリをcloneして `agent_install.sh` を実行する手動手順もあります。

## 変更履歴

- 2026-12-26: 初回登録
