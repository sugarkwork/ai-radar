---
name: "CARLA Simulator"
genre: "other"
url: "https://github.com/carla-simulator/carla"
repo: "carla-simulator/carla"
license: "MIT"
stars: 14878
language: "C++"
created: "2017-10-24"
updated: "2026-12-21"
forks: 4775
open_issues: 700
commits_30d: 88
commit_cadence: "daily"
commits_90d: 100
size_kb: 2778052
archived: false
flags: ["unverified"]
risk_notes: "投稿の取得済み抜粋は一覧の途中で切れており、CARLAについて投稿者が述べた具体的な用途や記述は確認できません。READMEが示す主な用途は自動運転システムの開発・学習・検証です。添付READMEはue58-devブランチ向けで、ue4-dev版とは大きな違いがあると記載されています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134303837624189034"]
fetched_at: "2026-12-21T19:27:44.476032+00:00"
---

# CARLA Simulator

## 出来ること

- 自動運転システムの開発・学習・検証向けシミュレーション基盤です。センサー構成や環境条件を指定でき、都市レイアウト、建物、車両のデジタルアセットを提供するとREADMEに記載されています。

## 目的・背景

- 自動運転研究向けに開発され、オープンソースのコードとプロトコル、利用可能なデジタルアセットを提供するとREADMEは説明しています。

## 依存関係

- UE 5.8版のビルドにはCARLAのUnreal Engine 5.8フォークへのアクセスが必要です。GitHubアカウントをEpic Gamesにリンクし、Git認証情報でリポジトリの取得を認証する手順が示されています。READMEはPROJ、SQLite、Xerces-Cなどの依存・統合ライセンスにも言及しています。

## 実行条件

- READMEの推奨環境はUbuntu 22.04または24.04、Windows 11、32 GB超のRAM、16 GB以上のVRAMを備えたNVIDIA RTX 3070/3080/3090、RTX 4090/5090以上などです。UE 5.8版はUbuntu 20.04およびWindows 10以下では動作しないと明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UE 5.8版は`git clone -b ue58-dev https://github.com/carla-simulator/carla.git CarlaUE5`で取得します。Linuxではリポジトリのルートから`./CarlaSetup.sh --interactive`、Windowsでは`CarlaSetup.bat`を実行します。セットアップ後のビルド手順として、READMEはCMakeでのConfigureと`cmake --build Build`を案内しています。Linuxの無人セットアップにはGitHub認証情報を環境変数`GIT_LOCAL_CREDENTIALS`に設定して`sudo -E ./CarlaSetup.sh`を実行する手順もあります。

## 変更履歴

- 2026-12-22: 初回登録
