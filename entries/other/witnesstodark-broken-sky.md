---
name: "World of Oldcraft: The Broken Sky"
genre: "other"
url: "https://github.com/witnesstodark/broken-sky"
repo: "witnesstodark/broken-sky"
license: "MIT"
stars: 260
language: "C++"
created: "2026-12-16"
updated: "2026-12-16"
forks: 97
open_issues: 9
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 491282
archived: false
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2134865192018497854"]
fetched_at: "2026-12-21T05:40:20.419418+00:00"
---

# World of Oldcraft: The Broken Sky

## 出来ること

- 公式READMEは、本作をUnreal Engine 5.9製のオンラインMMOとして紹介しています。37クエスト、6種族、5クラスがあり、パーティー・チャット・ギルドに対応した専用サーバーでのマルチプレイと、ソロプレイが可能と説明されています。READMEによると、ゲーム内にはクエストなどを行うシミュレーション上の冒険者も登場します。

## 目的・背景

- READMEで作者は、2026年11月にClaude Fable 5.2へ概要、クラウドPC、100億トークンの目標を与え、ほぼ単独で8日間開発させた結果が126.6億トークンで、その後さらに1週間、エージェントチームで修正を続けたと説明しています。README記載の最終値は495億トークン、API価格換算で約2万2,000ドルです。これらは作者による開発経緯・費用の説明です。

## 依存関係

- README記載の開発環境はWindows、Unreal Engine 5.9、Visual Studio 2022、Python 3.11、Git LFSです。アセット取得スクリプトは別のファイルサーバーから約4.3 GBをダウンロードすると説明されています。

## 実行条件

- プレイ用ビルドはREADMEからitch.ioへ案内されています。ソースから作業する場合のREADME記載条件はWindows、Unreal Engine 5.9、Visual Studio 2022、Python 3.11、Git LFSです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のPowerShell手順：
```powershell
git clone https://github.com/witnesstodark/broken-sky.git
cd broken-sky
python game/Tools/get_assets.py
$env:BROKEN_SKY_ENGINE = "C:\Program Files\Epic Games\UE_5.9"
python game/Tools/setup.py
pwsh -File game/Tools/build.ps1
```
READMEによると、`get_assets.py`はアート素材を取得してファイルを検証し、接続が中断した場合は再実行で続きから取得できます。

## 変更履歴

- 2026-12-21: 初回登録
