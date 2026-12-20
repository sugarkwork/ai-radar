---
name: "Intersect Engine"
genre: "other"
url: "https://github.com/AscensionGameDev/Intersect-Engine"
repo: "AscensionGameDev/Intersect-Engine"
license: "unknown"
stars: 296
forks: 398
open_issues: 9
size_kb: 42129
language: "C#"
created: "2020-02-09"
updated: "2026-11-08"
archived: false
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/dextune/status/2122132547467661555"]
fetched_at: "2026-12-20T05:17:42.214932+00:00"
---

# Intersect Engine

## 出来ること

- 公式READMEによると、Intersectはプログラミング経験や複雑なセットアップなしで2D MMORPGを作るためのゲーム開発スイートです。MonoGameを利用し、商用プロジェクトでも使えるカスタムアセットが付属すると説明されています。ビルトインのサーバーウェブサイト機能も案内されています。

## 目的・背景

- ゲーム制作を始めやすくすることを目的とするエンジンとして、公式READMEは「start developing your game in minutes」と紹介しています。これはREADME上の説明であり、制作時間や使いやすさを独立に確認したものではありません。

## 依存関係

- 開発・ビルドに必要なものとして、READMEは.NET 8 SDKを挙げています。ソースを手動で取得する場合は、サブモジュール取得用のGitも必要とされています。

## 実行条件

- READMEでは、エディターはDirectXを使うためWindowsで実行する必要がある一方、ゲームはOpenGLをサポートするデスクトップOSでホスト・プレイできると説明されています。ソースのビルドには.NET 8 SDKが必要です。ライセンスはプロジェクトごとに分かれており、第三者ライブラリにも各自のライセンスが適用されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから開発する場合、READMEの手順はリポジトリをcloneし、`git submodule update --init --recursive`を実行して依存サブモジュールを取得する流れです。非Windows環境では追加で`git apply disable-windows-only.patch`を実行します。ビルドはIDEまたは`dotnet build -p:Configuration=Debug -p:PackageVersion=0.8.0-beta -p:Version=0.8.0`で行えます。デバッガーからクライアントを起動するには`assets/development/client`にアセットが必要とREADMEに記載されています。

## 変更履歴

- 2026-12-20: 初回登録
