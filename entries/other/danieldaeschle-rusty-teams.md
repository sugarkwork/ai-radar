---
name: "Rusty Teams"
genre: "other"
url: "https://github.com/danieldaeschle/rusty-teams"
repo: "danieldaeschle/rusty-teams"
license: "MIT"
stars: 2339
language: "Rust"
created: "2026-10-07"
updated: "2026-12-16"
forks: 270
open_issues: 271
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 60600
archived: false
flags: ["unverified"]
risk_notes: "非公式クライアントで、TeamsのWeb API変更により動作が変わる可能性がある。通話・会議機能は不安定とREADMEに記載。機能の実機動作や実用性は独立に確認していない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2132996750042448090"]
fetched_at: "2026-12-16T14:39:58.315377+00:00"
---

# Rusty Teams

## 出来ること

- Teamsのチャットやチャネル、メッセージ操作、既読通知、オフライン全文検索、Ctrl+K切り替えなどを備えるとREADMEは説明している。通話・会議機能も列挙されているが、READMEは不安定とし、音声・映像の途切れ、参加失敗、クラッシュの可能性を挙げている。MCPサーバーは初期状態で無効で、許可したチャットの読み取りや返信・リアクションの提案に使うと説明されている。

## 目的・背景

- Microsoft Teamsの非公式ネイティブクライアント。READMEによると、Teams Webと同じWeb APIを使い、隠しブラウザ上でTeamsにサインインして、そのページのトークンをAPI呼び出しに利用する。APIは変更される可能性がある。

## 依存関係

- READMEは、WindowsではWebView2、LinuxとmacOSではブラウザを使う構成を説明している。Linuxでは通話にglibが必要。

## 実行条件

- Windows、Linux、macOSに対応するとREADMEに記載。Windowsはx64とARM64、macOSはApple SiliconかつmacOS 14以降の配布物が示されている。Linuxの配布形式はtar.gz、AppImage、deb、rpm、Arch package、Flatpak。LinuxとmacOSのサインインにはブラウザを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallに従い、利用環境向けのビルドをReleasesから取得して起動し、職場アカウントでサインインする。これはREADMEに記載された手順で、ここでは実機での動作を確認していない。

## 変更履歴

- 2026-12-16: 初回登録
