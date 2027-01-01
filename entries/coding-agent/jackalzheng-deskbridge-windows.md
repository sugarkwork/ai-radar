---
name: "DeskBridge for Windows"
genre: "coding-agent"
url: "https://github.com/JackalZheng/deskbridge-windows"
repo: "JackalZheng/deskbridge-windows"
license: "MIT"
stars: 39
language: "C#"
created: "2026-12-03"
updated: "2026-12-16"
forks: 5
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 13
size_kb: 514
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はMuseDeskの複数アカウント即時切替と左右分割討論を主張するが、対象リポジトリREADMEはMuse向けWindowsアプリとローカルbridgeを説明しており、これらの投稿機能を確認できない。 投稿では複数アカウント切替と左右分割討論を説明しているが、READMEが説明するのはMuseのWindowsアプリと、ファイル管理・プログラムやスクリプトの実行・DaVinci Resolve操作を行うbridge。投稿の機能説明は本リポジトリについて確認できず、別途確認が必要。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137926868158263721"]
fetched_at: "2027-01-01T00:17:08.718923+00:00"
---

# DeskBridge for Windows

## 出来ること

- READMEによると、DeskBridgeはMuse向けの非公式Windowsデスクトップアプリとローカルbridgeを提供する。bridgeを通じてファイル管理、プログラムやスクリプトの実行、DaVinci Resolve操作ができると説明されている。READMEは、bridgeがtoken認証後にPC上で広範な操作を許可すること、操作内容を監査ログで確認できることも説明している。投稿の複数アカウント切替・左右分割討論機能はREADMEでは確認できない。

## 目的・背景

- READMEは、Meta公式Windowsアプリにないshell・スクリプト・端末コマンドの実行を補うコミュニティプロジェクトと説明している。公式アプリとは併存し、置き換えないとしている。Muse Code向けではなく、個人向けMuseエージェント用と明記されている。

## 依存関係

- READMEはbridgeの利用にTailscaleとOpenSSH Serverのセットアップを案内し、初回Setup画面で状態を確認すると説明している。ソースからビルドする場合の詳細はREADMEが案内するSETUP.mdを参照するよう記載されている。

## 実行条件

- README記載の対象はWindows。配布版はアーキテクチャごとのzipで、インストーラーはない。実行時は展開フォルダー内のDeskBridge.exe、DLL、helpersフォルダーを一緒に保つ。バイナリは署名されていない。bridgeは127.0.0.1と端末自身のTailscaleアドレスにbindし、インターネットへの公開や8765番ポートの転送をしないようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Releasesから対象アーキテクチャのzipを取得して展開し、DeskBridge.exeを起動してMuseアカウントでサインインする。初回のSmartScreen表示では署名なしアプリであることを踏まえた実行操作が必要とされる。bridgeを使う場合は初回起動時のSetup画面からTailscale、bridge、OpenSSH Serverを確認し、詳細手順はSETUP.mdを参照する。READMEはダウンロード後にSHA-256をリリース掲載値と照合する手順も示している。

## 変更履歴

- 2027-01-01: 初回登録
