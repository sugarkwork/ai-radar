---
name: "EasyDuel 双网格地形工具"
genre: "other"
url: "https://github.com/XiaoMuSWW/EasyDuel"
repo: "XiaoMuSWW/EasyDuel"
license: "MIT"
language: "GDScript"
created: "2026-12-31"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 335
archived: false
flags: ["unverified"]
risk_notes: "READMEではGodot 4.8 stableで開発・テストしたと記載されている。実環境での独立した動作確認は未実施。"
stars: 1
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138877899256349073"]
fetched_at: "2027-01-01T13:10:43.618027+00:00"
---

# EasyDuel 双网格地形工具

## 出来ること

- Godot 4向けの双网格地形プラグイン。地形タイプを描くと隣接する4つの表示セルを更新する。九宫格、四邻域、Blob 47、単一タイルのアトラスを4×4双网格アトラスに変換でき、既存のTileMapLayerも取り込める。地形の描画、消去、Undo/Redo、アトラス変換の操作例がREADMEにある。

## 目的・背景

- 地形タイプの編集と表示用タイルの更新を分け、論理グリッド上で地形を描けるようにするGodotプラグイン。

## 依存関係

- READMEによるとプラグインはGDScriptのみで実装され、外部依存はない。

## 実行条件

- Godot 4向け。READMEではGodot 4.8 stableで開発・テストし、4.3の機能マークを保持すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プラグインZIPをGodotプロジェクトのルートへ展開し、res://addons/easy_duel/plugin.cfgがあることを確認して、プロジェクト設定のプラグイン画面からEasyDuelを有効化する。既存プロジェクトにソースから入れる場合はaddons/easy_duel/をコピーする。詳細な変換ルールや制限はリポジトリ内のプラグイン使用手册を参照。

## 変更履歴

- 2027-01-01: 初回登録
