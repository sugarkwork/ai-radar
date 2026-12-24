---
name: "Stride"
genre: "other"
url: "https://github.com/stride3d/stride"
repo: "stride3d/stride"
license: "MIT"
stars: 8026
language: "C#"
created: "2018-06-08"
updated: "2026-12-24"
forks: 1218
open_issues: 681
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 75763
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123038520000368777"]
fetched_at: "2026-12-24T04:04:16.839754+00:00"
---

# Stride

## 出来ること

- READMEによると、StrideはリアルなレンダリングとVRを想定したC#ゲームエンジン。Game Studioでゲームやアプリのコンテンツを視覚的に作成・管理でき、Stride CLIではエディターを開かずにプロジェクト作成などを行える。

## 目的・背景

- モジュール性を備え、ゲーム制作者に開発上の柔軟性を提供することを目指す。READMEはソースからのビルドや開発参加者向けで、ゲーム制作を始める場合は公式マニュアルのGet startedを案内している。

## 依存関係

- READMEに記載されたソースビルドの前提条件は、Git（LFSを含む）とVisual Studio 2026。必要なワークロードは.NETデスクトップ開発（.NET 10 SDKを含む）およびC++によるデスクトップ開発。

## 実行条件

- READMEのCLI例は.NETツールとしてStride.Cliをインストールし、Stride SDKを導入して利用する。ソースビルド手順はStride.slnxをVisual Studioで開き、Stride.GameStudioまたは実験的なStride.GameStudio.Avalonia.Desktopをビルドする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIで試す場合は、`dotnet tool install -g Stride.Cli`、`stride sdk install`、`stride new fps -n MyShooter`の順に実行し、生成されたプロジェクトで`dotnet run --project MyShooter.Windows`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
