---
name: "dnSpyEx"
genre: "other"
url: "https://github.com/dnSpyEx/dnSpy"
repo: "dnSpyEx/dnSpy"
license: "GPL-3.0"
stars: 11656
language: "C#"
created: "2021-05-27"
updated: "2026-12-12"
forks: 816
open_issues: 144
commits_30d: 26
commit_cadence: "daily"
commits_90d: 31
size_kb: 43546
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/0xluffy_eth/status/2131728291124179002"]
fetched_at: "2026-12-14T10:48:29.060795+00:00"
---

# dnSpyEx

## 出来ること

- 公式READMEは、ソースコードがなくても.NETおよびUnityアセンブリをデバッグ・編集できると説明しています。デバッガではブレークポイント、ステップ実行、変数表示、複数プロセスのデバッグなどを提供し、アセンブリエディタではC#またはVisual Basicでの編集やIL編集を案内しています。

## 目的・背景

- READMEによると、dnSpyExはdnSpyプロジェクトの非公式な継続プロジェクトです。

## 依存関係

- READMEは、ILSpy、Roslyn、dnlibなどのオープンソースライブラリを使用していると記載しています。Unityゲームのデバッグには別リポジトリ「dnSpy-Unity-mono」も必要としています。

## 実行条件

- READMEには、安定版バイナリの配布先としてGitHub Releasesが記載されています。ビルド手順はPowerShellを使い、リポジトリをrecursive cloneしてビルドスクリプトを実行する方法です。詳細な環境要件はREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド手順：`git clone --recursive https://github.com/dnSpyEx/dnSpy.git`、`cd dnSpy`、`./build.ps1 -NoMsbuild`。READMEは代替として`dotnet build`も記載しています。安定版バイナリは公式Releasesから入手できます。

## 変更履歴

- 2026-12-14: 初回登録
