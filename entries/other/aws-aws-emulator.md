---
name: "AWS Emulator"
genre: "other"
url: "https://github.com/aws/aws-emulator"
repo: "aws/aws-emulator"
license: "CC0-1.0"
stars: 10474
language: "Rust"
created: "2026-09-11"
updated: "2026-12-04"
forks: 544
open_issues: 653
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1830338
archived: false
flags: ["unverified"]
risk_notes: "READMEは本ツールを本番利用やセキュリティテストに使わないよう案内している。Telemetryは既定で有効。各AWSサービスの対応度には差があり、リリースごとのfidelity scoresと既知の問題を確認する必要がある。リポジトリのライセンス表示はCC0-1.0だが、READMEによるとvendor/内のコードはApache-2.0。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2120747164875759867"]
fetched_at: "2026-12-05T17:18:13.764961+00:00"
---

# AWS Emulator

## 出来ること

- 公式READMEによると、AWS APIのローカルエミュレーターとして、AWSを呼び出さずにローカルマシン、開発サーバー、CIでソフトウェアをテストできる。AWSアカウントは不要で、リクエストはエミュレーターに送られる。GUIはなく、起動後に環境変数でAWS CLIまたはSDKの接続先をエミュレーターに向ける方法と、SDKにエミュレーターのHTTPクライアントを渡す組み込みモードが記載されている。

## 目的・背景

- AWSリソースを使わずにアプリケーションを構築・テストするためのツール。READMEは本番ワークロードやセキュリティテストでの使用を避けるよう案内している。投稿にある開発体制や修正件数等は投稿者の説明で、READMEからは確認できない。

## 依存関係

- ソースからビルドする場合はRust/Cargo、Cコンパイラー、少なくとも100 GBの空きディスク容量、およびマルチコアマシンが必要とREADMEに記載。通常の利用者はビルド済みパッケージを使う案内がある。WindowsとmacOSでソースビルドする場合はDockerを使う。

## 実行条件

- ソースビルドの対応OSはLinux (x86_64、aarch64)。WindowsとmacOSではDockerを使用する。ローカルプロセスは自己署名証明書を使い、127.0.0.1:9297でHTTPSを提供する。AIコーディングエージェント向け導入手順にはAWS CLI 2.35.0以降が必要。AWSサービスごとの互換性には差があるため、リリースのfidelity scoresと既知の問題を参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのAIコーディングエージェント向け手順: AWS CLI 2.35.0以降を用意し、`aws agent-toolkit add-skill --skill-name aws-emulator --region us-east-1` を実行してスキルを追加し、その後エージェントにエミュレーターのセットアップを依頼する。WindowsとmacOSでDockerを使う手順、および追加のセットアップ詳細は公式ユーザーガイドを参照する。ここでは手順の実行確認はしていない。

## 変更履歴

- 2026-12-05: 初回登録
