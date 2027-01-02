---
name: "MBHaxe"
genre: "other"
url: "https://github.com/RandomityGuy/MBHaxe"
repo: "RandomityGuy/MBHaxe"
license: "MIT"
stars: 242
language: "Haxe"
created: "2021-05-28"
updated: "2026-12-30"
forks: 28
open_issues: 4
commits_30d: 20
commit_cadence: "daily"
commits_90d: 39
size_kb: 861453
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126541599635378489"]
fetched_at: "2027-01-02T04:57:23.653320+00:00"
---

# MBHaxe

## 出来ること

- Marble Blast Gold、Ultra、Platinum、PlatinumQuestのHaxe移植。READMEにはWebブラウザー、Windows、Mac、Linux、Android、iOSでの配布案内があり、Xbox向けUWP版はMarble Blast Ultraについて記載されています。UltraとPlatinumではWindows、Mac、Linux、Web、Android、iOS間のマルチプレイに対応するとREADMEに記載。リプレイ録画・再生、巻き戻し、コントローラー操作も案内され、コントローラー対応はUltraが完全、他作品は不完全とされています。

## 目的・背景

- READMEによると、Marble Blast Gold、Ultra、Platinum、PlatinumQuestのHaxe移植です。物理演算コードはOpenMBU由来で、衝突判定コードは作者独自、ゲームロジックは一部を独自実装し一部をMarble Blast Web Portから許可を得て使用したと説明されています。

## 依存関係

- ビルドにはHaxe 4.3.0以上が必要です。READMEはheaps、Hashlink/Cネイティブ向けのhlsdl、datachannel、ブラウザー向けのstb_ogg_soundとzip 1.1.0を挙げています。AndroidビルドにはAndroid NDK 18.1.5063045、platform SDK 31、zyheaps haxelib等が必要と記載されています。

## 実行条件

- Mac版は.appを/Applicationsまたは~/Applicationsに置き、未署名のためGatekeeperを回避する必要があるとREADMEに記載。iOS版は.ipaをサイドロードする形式で、直接インストールには対応せず、LiveContainerやAltStore互換ストア等を使う案内があります。Xbox版はDeveloper Modeを有効にしてサイドロードします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存ビルドはREADMEのPlay欄からブラウザー版を開くか、対象プラットフォームのDownloadリンクから取得します。ソースをビルドする場合、masterはMarble Blast Platinum用で、Ultraはmbu-port、Goldはmbg、PlatinumQuestはpqブランチを使います。依存関係を準備した後、Hashlink向けは`haxe compile.hxml`を実行し、`hl marblegame.hl`で起動。ブラウザー向けは`haxe compile-js.hxml`を実行し、index.htmlがあるリポジトリディレクトリでWebサーバーを起動します。

## 変更履歴

- 2027-01-02: 初回登録
