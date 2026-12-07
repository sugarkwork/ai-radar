---
name: "Flax Engine"
genre: "other"
url: "https://github.com/FlaxEngine/FlaxEngine"
repo: "FlaxEngine/FlaxEngine"
license: "unknown"
stars: 7148
language: "C++"
created: "2020-12-09"
updated: "2026-12-06"
forks: 739
open_issues: 819
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 85094
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のlicenseはunknown。READMEは利用条件がFlax Engine EULAに従うと記載しているため、利用前にEULAの条件を確認すること。NDA対象プラットフォームのサポートはリポジトリに含まれない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/dextune/status/2120871738900885906"]
fetched_at: "2026-12-07T13:41:31.676664+00:00"
---

# Flax Engine

## 出来ること

- READMEによると、Flax EngineはC++とC#で書かれた3Dゲームエンジンで、3Dゲーム開発向けの機能を備える。リポジトリにはNDAで保護されたプラットフォームサポートを除くエンジンのソースコードが含まれる。

## 目的・背景

- READMEでは、Flaxベースのゲームで改変したソースを利用できるとしている。ソースの利用はFlax Engine EULAに従う。

## 依存関係

- ビルド環境として、WindowsではVisual Studio 2026以降、Windows 10 SDK以降、Visual C++ 2015 v140 toolset以降、Windows x64向け.NET 10 SDK以降、Git LFSが挙げられている。Linuxでは.NET 10 SDK以降、Vulkan SDK、Git LFS、Clang 14以降と、ディストリビューション別のパッケージが記載されている。MacではXcode 16.4以降、.NET 10 SDK以降、Vulkan SDKが必要とされる。

## 実行条件

- READMEにはWindows、Linux、Macそれぞれのビルド環境が記載されている。WindowsではFlax.slnxを開き、Editor.DevelopmentとWin64を選択する。LinuxではVisual Studio CodeのFlax|Editor.Linux.Development|x64設定を使う。MacではEditor.Mac.Development設定を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows: Git LFSを用意してリポジトリをLFS付きでcloneし、GenerateProjectFiles.batを実行。Flax.slnxを開いてEditor.DevelopmentとWin64を選び、Flax（C++）またはFlaxEngine（C#）をスタートアップに設定してビルドし、Flaxを実行する。Linux: Git LFS付きでcloneし、./GenerateProjectFiles.shを実行。Visual Studio Codeで開き、Flax|Editor.Linux.Development|x64設定でビルド・実行する。Mac: clone後にGenerateProjectFiles.commandを実行し、XcodeまたはVisual Studio Codeで開いてEditor.Mac.Development設定でビルド・実行する。

## 変更履歴

- 2026-12-07: 初回登録
