---
name: "Apple Core AI Models"
genre: "model-serving"
url: "https://github.com/apple/coreai-models"
repo: "apple/coreai-models"
license: "BSD-3-Clause"
language: "Swift"
created: "2026-06-08"
updated: "2026-12-28"
archived: false
stars: 2456
forks: 297
open_issues: 127
size_kb: 11167
commits_30d: 90
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137127851543683081"]
fetched_at: "2026-12-28T07:17:08.332399+00:00"
---

# Apple Core AI Models

## 出来ること

- Hugging FaceなどのオープンソースモデルをCore AI形式へエクスポートするレシピ、PyTorchでカスタムモデルを作成するためのPythonプリミティブ、Core AIモデルをアプリで実行するSwiftユーティリティ、コーディングエージェント向けスキルを提供する。エクスポートしたモデルは`.aimodel`ファイルとして利用できる。

## 目的・背景

- AppleのCore AIを使い、Appleプラットフォーム上でモデルをエクスポートし、アプリに統合して実行するためのモデルカタログ、開発用部品、実行時ユーティリティをまとめている。

## 依存関係

- READMEでは、モデルのエクスポート手順に`uv`を案内している。Swiftパッケージによるアプリ統合ではCore AI frameworkを使用する。言語モデルにはトークナイザーなどの追加リソースが必要な場合があり、拡散モデルは複数モデルを順に実行するパイプラインになる場合がある。

## 実行条件

- アプリ実行・統合の要件としてmacOSおよびiOS 27.0以降、Xcode 27.0以降を記載。Core AIはiOS Simulatorでは利用できず、実機またはgeneric iOS device destinationを選ぶ必要がある。Mac上でエクスポート済みモデルを直接実行するCLIツールにもXcode 27.0以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して`cd coreai-models`に移動し、`uv run coreai.model.registry --list-models`で対応モデル一覧を表示する。個別モデルのエクスポートは`models`内の該当READMEにある手順を参照する。

## 変更履歴

- 2026-12-28: 初回登録
