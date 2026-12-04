---
name: "source-recomp"
genre: "other"
url: "https://github.com/kanapitsas/source-recomp"
repo: "kanapitsas/source-recomp"
flags: ["unverified"]
risk_notes: "README記載の動作状況はプロジェクト側の報告であり、独立した実機検証ではない。"
stars: 151
forks: 25
open_issues: 9
size_kb: 6952
language: "C"
created: "2026-10-27"
updated: "2026-11-26"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RoundtableSpace/status/2120286629881630951"]
fetched_at: "2026-11-30T16:19:57.550845+00:00"
---

# source-recomp

## 出来ること

- Portal 2、Half-Life 2（Episode One、Episode Two、Lost Coastを含む）、PortalのLinux版x86コードをCに変換し、Apple silicon向けにコンパイルしてMac・iPhoneアプリを構築する。READMEではPortal 2はMacとiPhoneでプレイ可能、Half-Life 2はMacでプレイ可能・iPhoneでは実験的、Portalは実験的と報告されている。

## 目的・背景

- 利用者自身が所有するゲームからローカルにアプリとコードを生成するファンプロジェクト。リポジトリにはゲームファイルやValveのコードを含めない。生成物にはゲームが含まれるため、READMEは個人利用に留め共有しないよう求めている。

## 依存関係

- Apple silicon Mac、macOS 13以降、Xcode command line toolsが必要。SDL2、FreeType、Fontconfig、Metal rendererはリリースから提供され、Homebrew版を使う場合は `brew install sdl2 freetype fontconfig` と記載されている。対象ゲームのデータとLinuxバイナリも必要。

## 実行条件

- 対象ゲームを所有し、SteamからゲームデータとLinuxバイナリを取得していること。iPhone向け手順と動作条件の詳細はREADME内のInstall on iPhoneへの案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MacではリリースのNatif Installerを開き、README記載のSteam consoleコマンドで対象ゲームのLinuxバイナリを取得し、Installerでゲームを選んでBuildする。READMEはPortal 2とPortalで各約10分、Half-Life 2で約10〜20分としている。

## 変更履歴

- 2026-12-04: 初回登録
