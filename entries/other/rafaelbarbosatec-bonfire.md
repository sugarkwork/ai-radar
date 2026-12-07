---
name: "Bonfire"
genre: "other"
url: "https://github.com/RafaelBarbosatec/bonfire"
repo: "RafaelBarbosatec/bonfire"
license: "MIT"
stars: 1495
language: "Dart"
created: "2020-03-13"
updated: "2026-11-29"
forks: 196
open_issues: 6
commits_30d: 81
commit_cadence: "daily"
commits_90d: 81
size_kb: 352457
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/dextune/status/2120879290493673902"]
fetched_at: "2026-12-07T16:35:55.558333+00:00"
---

# Bonfire

## 出来ること

- READMEによると、Flame上でRPG形式などのゲームを構築するためのライブラリ。GameComponentと小さなmixinを組み合わせ、Player、Enemy、Ally、Npc、装飾などを構成できる。Tiledマップ、複数マップの世界、衝突とポータル、ジョイスティック・キーボード・マウス入力、近接・遠距離攻撃、投射物、ライフバー、行動ツリー、経路探索、センサー、視界、パーティクル、照明、シェーダー、カメラ効果、HUDなどを機能として挙げている。モバイル、デスクトップ、Webを対象としているとの説明。

## 目的・背景

- READMEは、複数のmixinがコンポーネントに直接メソッドやフィールドを追加して名前空間を混雑させていたことを説明し、Bonfire 4.0で`WithFeature`と`feature.{resource}`形式を導入したとしている。必要な機能を選んでゲームコンポーネントを組み立てる設計を掲げている。

## 依存関係

- READMEではFlameとの連携を説明し、Bonfire 4.0でFlame `^1.38.0`へ更新したと記載。Flutterでの利用手順を案内している。

## 実行条件

- README記載の最小手順は、`pubspec.yaml`のdependenciesに`bonfire: ^4.1.0`を追加すること。同梱exampleアプリは`cd example`、`flutter pub get`、`flutter run`で起動すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`pubspec.yaml`に`bonfire: ^4.1.0`を追加する。exampleを試す場合はリポジトリの`example`ディレクトリで`flutter pub get`を実行し、その後`flutter run`を実行する。READMEに記載された手順であり、このレビューでは実機実行を確認していない。

## 変更履歴

- 2026-12-07: 初回登録
