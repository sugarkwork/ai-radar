---
name: "SideInstaller"
genre: "other"
url: "https://github.com/FrizzleM/SideInstaller"
repo: "FrizzleM/SideInstaller"
license: "unknown"
stars: 2355
language: "Swift"
created: "2026-06-21"
updated: "2026-11-28"
forks: 193
open_issues: 84
commits_30d: 97
commit_cadence: "daily"
commits_90d: 100
size_kb: 23638
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく記載。アプリの実機動作や説明された効果は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/GitTrend0x/status/2126473697674322144"]
fetched_at: "2026-11-28T22:37:52.943144+00:00"
---

# SideInstaller

## 出来ること

- SideInstallerはiPhone上でSideStoreやLiveContainerを導入するiOSアプリです。READMEでは、ペアリング、プロビジョニング、インストールを端末上で行うと説明されています。ショートカットからの位置情報設定やIPAインストールなどの機能も記載されています。

## 目的・背景

- READMEによると、SideStoreなどの導入には従来PCが必要で、PCを持たない人の障壁になっていたため、iPhone上でセットアップできるアプリとして作られました。

## 依存関係

- READMEに記載された推奨導入手順では、Open MinisとLocalDevVPNを使用します。

## 実行条件

- README記載の要件はiOS 27以降。iOS 17.4以降はペアリングファイルが必要で、iOS 26.4以降26.xではリモートペアリングファイルが必要とされています。初回はWi-Fiが必要で、Appleアカウントの認証情報を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のiOS 27以降向け手順：App StoreからOpen MinisとLocalDevVPNを入れ、LocalDevVPNを接続。Open MinisのShell Terminalで `wget -qO- https://raw.githubusercontent.com/FrizzleM/siboot/main/minis/install.sh | sh` を実行し、案内に従ってペアリングとAppleアカウント認証を行います。完了後、LocalDevVPN接続中にSideInstallerを開き、Appleアカウントでログインして「Install SideStore」または「Install SideStore + LiveContainer」を選びます。READMEは公式配布元として https://sideinstaller.net/ とこのGitHubリポジトリを指定し、他サイトからのインストールを避けるよう注意しています。

## 変更履歴

- 2026-12-04: 初回登録
