---
name: "iDroid"
genre: "other"
url: "https://github.com/tiann/iDroid"
repo: "tiann/iDroid"
license: "GPL-3.0"
stars: 20621
language: "C++"
created: "2026-12-09"
updated: "2026-12-24"
forks: 2316
open_issues: 566
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 21087
archived: false
flags: ["unverified"]
risk_notes: "READMEはWork in progressと説明しています。記載された機能・性能・対応状況は作者の説明で、独立した実機検証は確認していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133710081443143966"]
fetched_at: "2026-12-25T00:03:56.241048+00:00"
---

# iDroid

## 出来ること

- READMEによると、Android端末上でiOSやiPadOSなどを通常のアプリ内で動かし、ホーム画面やアプリを利用できます。iOSの未暗号化IPAファイルのインストールにも対応すると説明されています。作者は開発中で、未実装機能や不具合があると明記しています。

## 目的・背景

- Android端末とApple製端末に共通するarm64を利用し、CPU命令のエミュレーションやハイパーバイザーを使わずにiOS系システムを実行することを目指すプロジェクトです。READMEでは、AppleのXNUカーネルの代わりにikernelを用いる仕組みを説明しています。

## 依存関係

- README記載の要件は、arm64とLSE atomicsに対応するプロセッサ、条件を満たすLinuxカーネル、十分なメモリと空き容量、Android 11以降および対応GPUです。ファームウェアはセットアップ時にAppleのサーバーから取得するか、端末内のファイルを選択します。GPU非対応端末ではCPU描画を選べますが、READMEは遅いと説明しています。

## 実行条件

- READMEの要件表では、iOS利用に6 GB RAM（8 GB推奨、4 GBは実験的）、50 GBの空き容量を記載しています。GPU利用にはAndroid 11以降と対応GPUが必要です。カーネル要件はLinux 4.19以降（pointer authenticationなし）、またはpointer authentication対応時はLinux 5.13以降かPAC key controlをバックポートしたカーネルです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからAPKを取得してインストールし、アプリの初回セットアップで端末要件を確認します。必要に応じてAndroidの子プロセス制限を解除し、Appleサーバーからファームウェアを取得（または端末内のファイルを指定）、端末上で準備して起動します。初回起動は数分かかるとREADMEにあります。

## 変更履歴

- 2026-12-25: 初回登録
