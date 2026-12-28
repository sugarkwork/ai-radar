---
name: "Godot Road Generator"
genre: "other"
url: "https://github.com/TheDuckCow/godot-road-generator"
repo: "TheDuckCow/godot-road-generator"
flags: ["unverified"]
risk_notes: "READMEはプロジェクトが未完成と明記しています。投稿にある動的なレーン変更の具体的な対応範囲は、READMEの機能一覧だけでは確定できません。"
stars: 1317
forks: 83
open_issues: 75
size_kb: 22234
language: "GDScript"
created: "2022-10-16"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 49
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125612980985299226"]
fetched_at: "2026-12-28T22:48:27.219154+00:00"
---

# Godot Road Generator

## 出来ること

- 道路ポイントの断面設定を補間して3D道路形状を生成し、レーン数・幅・路肩などを調整できます。READMEには交差点生成、RoadContainerの接続、道路に沿ったAIパスの自動配置、実行時のプロシージャル利用、glTF/glbへの書き出しが記載されています。

## 目的・背景

- READMEでは、道路メッシュの手作業や独自コードによる生成、グリッド状の道路アセットでは難しい道路配置や交差点作成を補う目的を説明しています。記載された機能・利点はプロジェクト作者による説明です。

## 依存関係

- READMEはGDScriptのみで、追加のコンパイルや依存関係は不要と説明しています。

## 実行条件

- READMEの対応表では、mainとdevはGodot 4.4以降、godot4.3ブランチはGodot 4.3以降、godot3ブランチはGodot 3.5〜3.6です。新規開発はdevブランチで行うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するGodot版に対応したGitHub Releasesの版を取得するか、Godot Asset Storeから入手し、プロジェクトに addons/road-generator をコピーします。READMEはGetting Startedチュートリアルと road_demos/demo_menu.tscn のデモ利用も案内しています。

## 変更履歴

- 2026-12-28: 初回登録
