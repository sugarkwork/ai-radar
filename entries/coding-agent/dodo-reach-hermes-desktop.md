---
name: "Hermes Desktop"
genre: "coding-agent"
url: "https://github.com/dodo-reach/hermes-desktop"
repo: "dodo-reach/hermes-desktop"
license: "MIT"
stars: 2042
language: "Swift"
created: "2026-04-08"
updated: "2026-06-19"
forks: 148
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 86030
archived: false
flags: ["unverified"]
risk_notes: "実機での動作と作者の機能説明は独立検証していない。READMEで説明される利用条件にはmacOS 14以降、Hermesデータ、実行ホスト上のpython3が含まれ、SSH利用では追加条件がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135223849826300078"]
fetched_at: "2026-12-22T17:30:35.082723+00:00"
---

# Hermes Desktop

## 出来ること

- 作者のREADMEによると、Hermes AgentをこのMac上またはSSH経由の別ホストで操作するmacOSネイティブアプリ。セッション、ワークフロー、Kanban、ファイル、skills、usage、cron jobs、端末を扱い、複数のHermesプロファイルに対応すると説明されている。配布アプリはApple SiliconとIntel Mac向けのuniversal macOS appとされる。

## 目的・背景

- 作者は、ブラウザーラッパーやgateway API、ホスト上のdaemon、ローカルミラーを追加せず、Hermesが動くマシンの状態を直接扱うMac用ワークベンチとして説明している。機能説明はREADMEに基づき、独立した実機検証ではない。

## 依存関係

- README記載の事前条件は、macOS 14以降、Hermesが動くマシンで利用できるpython3、ユーザーの~/.hermes・名前付きprofile・設定済みのcustom Hermes homeのいずれか。SSH接続ではSSHアクセス、受け入れ済みhost key、パスワードやhost key確認を求めない認証、ネットワーク経路も必要とされる。Sessions Chat、Terminal resume、workflow launchには、アプリが準備するshell PATHからhermes CLIを利用できる必要がある。

## 実行条件

- READMEの配布手順は、公式GitHub ReleaseからHermesDesktop.app.zipを取得し、展開してApplicationsへ移動、初回は右クリックからOpenするもの。作者はアプリがad-hoc署名でApple notarizationなしと説明し、macOSの初回警告に対する手順も掲載している。macOS 26.5.1 build 25F80で「damaged」警告が出る場合は、同じReleaseのSHA-256ファイルと照合後に対象アプリだけquarantineを外す手順が記載されている。ローカルビルドは公式リポジトリをcloneし、./scripts/build-macos-app.shを実行する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリでConnectionsを開きprofileを作成し、This MacまたはSSH Hostを選んで接続テストする。ローカル利用はThis Macを選択。SSH alias利用では、アプリのSSH alias欄に設定済みaliasを入力し、必要な場合を除きHost、User、Portは空欄にする。配布物の取得・確認と初回起動の詳しい手順はREADMEのInstall the app節を参照。

## 変更履歴

- 2026-12-22: 初回登録
