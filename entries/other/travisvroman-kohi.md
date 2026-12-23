---
name: "Kohi Game Engine"
genre: "other"
url: "https://github.com/travisvroman/kohi"
repo: "travisvroman/kohi"
license: "Apache-2.0"
stars: 1532
language: "C"
created: "2021-02-28"
updated: "2026-12-17"
forks: 119
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 37
size_kb: 479885
archived: false
flags: ["unverified"]
risk_notes: "作者は本プロジェクトを学習用とし、本番利用向けに最適化されておらずproduction-readyではないと明記。GitHubは定期更新のミラーで、最新状態とは限らない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122955465503961371"]
fetched_at: "2026-12-23T18:27:28.015771+00:00"
---

# Kohi Game Engine

## 出来ること

- C99とVulkanを使い、3Dゲームエンジンを一から構築する学習用プロジェクト。READMEは、設計上の判断とその理由を扱うYouTubeシリーズ（現在はTwitch配信）を案内している。エンジンは大部分が独自実装で、READMEには3Dエンジンとしての開発目標が記載されている。

## 目的・背景

- ゲーム開発を学ぶ人向けに、エンジンを一から作る過程と設計判断を学ぶための教材。作者は、本番品質の製品向けではなく、Unity・Unreal・Godotの代替を目指すものでもないと説明している。

## 依存関係

- READMEでは各プラットフォームに事前導入が必要な依存関係があるとしているが、提示されたREADME本文では詳細一覧を確認できない。

## 実行条件

- READMEが公式にサポートすると記載するデスクトップOSはWindows、GNU/Linux、macOS。コードはC99で、GNU/LinuxとmacOSではPOSIX.1-2008を対象とする。最新のclangが推奨・公式サポート対象で、gcc等の他コンパイラは公式サポート外。MSVC/Visual Studio用ソリューションは提供しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsのREADME記載手順: SVNまたはGitを用意し、推奨されるSVNでは `svn checkout https://svn.kohiengine.com/svn/kohi/trunk kohi` で取得する（GitHubから取得する場合は再帰的クローン）。初回は `make setup` を実行し、Makeがなければ `get_deps_win32.bat` を実行してから再試行する。`build-debug.bat` でビルドし、最後に `import-updated-assets.bat` でアセットを変換する。READMEではGitHubをSVNのミラーとし、最新コードはSVNのtrunkを参照するよう案内している。

## 変更履歴

- 2026-12-23: 初回登録
