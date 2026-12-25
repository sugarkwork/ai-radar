---
name: "EnTT"
genre: "other"
url: "https://github.com/skypjack/entt"
repo: "skypjack/entt"
license: "MIT"
stars: 13346
language: "C++"
created: "2017-03-27"
updated: "2026-12-25"
forks: 1127
open_issues: 13
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 42781
archived: false
flags: ["unverified"]
risk_notes: "READMEにある性能やメモリ使用量の優位性、Minecraftでの利用と全プラットフォームで十分にテスト済みという記述は作者側の説明で、独立した実測・検証は確認していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Maxdkhye/status/2133216901128200562"]
fetched_at: "2026-12-25T21:24:51.391287+00:00"
---

# EnTT

## 出来ること

- 公式READMEによると、EnTTはC++のheader-onlyライブラリで、ECS、RTTI、実行グラフ構築、ランタイムリフレクション、リソース管理、デリゲート、シグナルハンドラー、イベントディスパッチャーなどを提供します。ECS API例ではregistryにentityを作成し、positionやvelocityを追加し、registry.view<const position, velocity>()で対象を取得しています。

## 目的・背景

- ゲーム開発などで使われるECSを含む、C++向けの汎用ライブラリです。公式READMEは性能や平均的なメモリ使用量について作者の評価を述べていますが、比較条件を揃えた独立検証としては確認していません。

## 依存関係

- READMEはheader-onlyと説明し、STLのユーザー実装をサポートするとしています。追加依存関係の詳細は提示されたREADME本文から確認できません。

## 実行条件

- modern C++で書かれたheader-onlyライブラリです。READMEの例は#include <entt/entt.hpp>を使用します。必要なC++規格や具体的なコンパイラ・OS条件は提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、<entt/entt.hpp>をインクルードしてentt::registryを作成します。registry.create()でentityを作り、registry.emplace<position>(entity, ...)などでcomponentを登録します。registry.view<const position, velocity>()を取得し、view.each()またはrange-forで該当entityとcomponentを処理します。

## 変更履歴

- 2026-12-25: 初回登録
