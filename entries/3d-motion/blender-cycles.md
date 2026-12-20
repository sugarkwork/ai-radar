---
name: "Cycles"
genre: "3d-motion"
url: "https://github.com/blender/cycles"
repo: "blender/cycles"
license: "Apache-2.0"
stars: 699
language: "C++"
created: "2022-02-15"
updated: "2026-12-08"
forks: 172
open_issues: 5
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 100
size_kb: 21719
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:29:21.436989+00:00"
---

# Cycles

## 出来ること

- パストレーシングによるレンダリングを行う。READMEでは、単体アプリまたはHydraレンダーデリゲートとしてビルドできると説明している。

## 目的・背景

- インタラクティブ性と使いやすさを重視しつつ、多くの制作向け機能をサポートするレンダラーとして説明されている。これはREADMEの説明であり、独立した性能評価ではない。

## 依存関係

- READMEだけでは依存関係を特定できない。

## 実行条件

- 単体アプリまたはHydraレンダーデリゲートとしてビルドできる。ビルド手順はREADMEからリンクされたBUILDING.mdを参照する。リポジトリにはテスト用に使えるXMLシーン例が含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビルド後、例として `./cycles scene_monkey.xml` を実行する。サンプル数と出力先を指定する例は `./cycles --samples 100 --output ./image.png scene_monkey.xml`。OSやビルド依存関係の詳細はREADME本文では確認できない。

## 変更履歴

- 2026-12-20: 初回登録
