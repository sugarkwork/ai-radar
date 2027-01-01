---
name: "O3DE (Open 3D Engine)"
genre: "other"
url: "https://github.com/o3de/o3de"
repo: "o3de/o3de"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはライセンス条件をLICENSE*.TXTへ案内していますが、その内容は今回の資料に含まれていません。ライセンス名と具体的な利用条件は未確認です。 GitHub APIでライセンスを確認できていません。"
stars: 10064
forks: 2645
open_issues: 3514
size_kb: 235650
language: "C++"
created: "2021-04-05"
updated: "2027-01-01"
archived: false
commits_30d: 72
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/marfinxx/status/2138978667459993845"]
fetched_at: "2027-01-01T21:19:10.724648+00:00"
---

# O3DE (Open 3D Engine)

## 出来ること

- READMEは、O3DEをゲーム、3Dワールド、高忠実度シミュレーションの制作に使えるオープンソースの実時間・マルチプラットフォーム3Dエンジンと説明しています。投稿者はPBRワールドを扱う「AAA 3D engine」と紹介しています。

## 目的・背景

- READMEによると、開発者やコンテンツ制作者がゲーム、映画品質の3Dワールド、高忠実度シミュレーションを制作するためのエンジンです。

## 依存関係

- GitHubから取得する手順ではGit LFSが必要です。READMEのWindowsビルド要件にはVisual Studio 2019 16.9.2以上とCMake 3.25.0以上が記載されています。Wwise Audio SDKはオプションです。

## 実行条件

- READMEのWindows向け手順では、Visual StudioのGame Development with C++、MSVC v142、C++ 2019 redistributable updateを挙げています。最新のシステム要件はREADMEから案内される公式ドキュメントを参照するよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Git LFSをインストールして `git lfs install` を実行し、`git clone https://github.com/o3de/o3de.git` で取得します。WindowsではREADME記載のVisual StudioとCMakeを用意し、例に沿って `cmake -B <build path> -S <source path> -G "Visual Studio 16" -DLY_3RDPARTY_PATH=<3rdParty package path>` を実行します。その後 `scripts\o3de.bat register --this-engine` でエンジンを登録します。

## 変更履歴

- 2027-01-01: 初回登録
