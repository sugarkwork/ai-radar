---
name: "Arch"
genre: "other"
url: "https://github.com/genaray/Arch"
repo: "genaray/Arch"
license: "Apache-2.0"
stars: 1894
language: "C#"
created: "2022-10-13"
updated: "2026-12-09"
forks: 183
open_issues: 40
commits_30d: 22
commit_cadence: "daily"
commits_90d: 25
size_kb: 1802
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2121845656218419403"]
fetched_at: "2026-12-17T19:10:20.145087+00:00"
---

# Arch

## 出来ること

- ゲーム、シミュレーション、データ指向アプリケーション向けのC# Entity Component System（ECS）。エンティティをアーキタイプと既定16KBのチャンクに格納し、クエリ、バルク／バッチ操作、マルチスレッドクエリ、ジェネリック／非ジェネリックAPIを提供するとREADMEは説明している。AOTにも対応すると記載。READMEの性能比較は作者側の測定主張であり、独立検証ではない。

## 目的・背景

- エンティティ、コンポーネント、クエリに絞った小規模なコアを提供し、システムや永続化、インスペクターなどは必要に応じて拡張で追加する設計。

## 依存関係

- READMEは依存パッケージの一覧を示していない。

## 実行条件

- README記載の対象は.NET Standard 2.1、.NET 6、.NET 8、.NET 10。Unity、GodotなどC#プロジェクトとの統合ガイドがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- C#コンソールプロジェクトで `dotnet add package Arch --version 3.2.0` を実行して導入する。READMEのQuickstartでは `using Arch.Core;`、`World.Create()` と `world.Create(...)` でワールドとエンティティを作成し、`QueryDescription().WithAll<Position, Velocity>()` と `world.Query(...)` で両コンポーネントを持つエンティティを走査して位置を更新する例を示している。README掲載手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-17: 初回登録
