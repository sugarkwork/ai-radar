---
name: "Free Low-Poly Characters (CC0): 8 rigged blocky characters"
genre: "3d-motion"
url: "https://github.com/Vuena/free-low-poly-characters-cc0"
repo: "Vuena/free-low-poly-characters-cc0"
license: "CC0-1.0"
stars: 5
language: "GDScript"
created: "2026-11-12"
updated: "2026-11-26"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2419
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとGodotサンプルプロジェクトはGodotエディタで未テストです。README記載の機能・利用条件は配布者の説明に基づき、独立した動作確認はありません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135238910704009348"]
fetched_at: "2026-12-22T08:33:06.905554+00:00"
---

# Free Low-Poly Characters (CC0): 8 rigged blocky characters

## 出来ること

- 8体のローポリキャラクター（Hero、Knight、Wizard、Pirate、Astronaut、Robot、Zombie、Princess）を収録。全キャラクターが共通の22ボーン人型骨格とMixamo互換のボーン名を使い、idle、walk、run、jump、fall、wave、cheer、dance、punch、deathの10アニメーションを各30 fpsで備えます。GLBとFBXを同梱し、Godot 4、Unity、Unreal Engine、Blender、three.jsなどで使う手順をREADMEに掲載。

## 目的・背景

- 大きなキャラクターパックから8体を公開した無料サンプルとREADMEは説明しています。共通骨格とクリップ名により、キャラクター差し替え時もコードを変えずに済むというのは配布者の説明です。

## 依存関係

- READMEは特定の外部依存関係を必須としていません。Godotサンプルを使う場合はGodot 4.2以降が必要と記載されています。

## 実行条件

- Godot 4ではGLBをプロジェクトへ入れるかGodot/をプロジェクトとして開きます。glTFのクリップはループ設定なしで読み込まれるため、ループさせるクリップのLoop ModeをLinearに設定します。UnityではFBXをインポートしてRigをHumanoidまたはGenericにします。Unreal EngineではFBXまたはglTF importer経由のGLB、BlenderではGLBをインポート。three.jsではGLTFLoaderでGLBを読み込み、クリップ名で再生します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Godot 4.2以降でGodot/をプロジェクトとして開くか、任意のGLBを自分のGodotプロジェクトへ追加します。ループさせたいクリップのLoop ModeをLinearに設定します。GodotサンプルではUp/Downでクリップを切り替えられるとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
