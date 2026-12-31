---
name: "Rigger"
genre: "3d-motion"
url: "https://github.com/asu37/Rigger"
repo: "asu37/Rigger"
license: "GPL-3.0"
stars: 10
language: "Python"
created: "2026-10-18"
updated: "2026-10-19"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 386
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138379605774082537"]
fetched_at: "2026-12-30T23:53:14.111415+00:00"
---

# Rigger

## 出来ること

- Blender用のモジュラー自動リギングアドオン。人型、四足動物、馬、鳥などのテンプレートからコントロールリグを生成でき、既存のMixamo・Unreal等のアーマチュアにもQuick Rigでコントロールを追加できる。READMEにはFK/IK、スキニング、モーションのリターゲット、FBX/glTF出力などが記載されている。これらはREADMEの機能説明で、独立した実機検証はしていない。

## 目的・背景

- キャラクター向けのアニメーション用コントロールリグを作成し、スキニング、モーションキャプチャやMixamoアニメーションのリターゲット、ゲームエンジン向けのスケルトン出力を行う目的。

## 依存関係

- READMEではBlender 4.2以降が対象で、Blender 5.2でテスト済みと記載。開発テストにはBlender本体または`bpy`モジュール（`pip install bpy`）を使えると説明されている。オプションのAIポーズモデルや動画からのモーションキャプチャ機能について、必要な追加依存関係の詳細はREADME抜粋に記載がない。

## 実行条件

- README記載の導入手順は`python build.py`で配布zipを生成し、BlenderのPreferences > Get Extensions > Install from Diskからインストールする方法。インストール後は3D Viewportのサイドバー（Nキー）のRiggerタブから利用する。Blender 4.2以降が対象とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順：1) ReferenceでHumanを選ぶか、メッシュ上に6つのSmart Markersを置いてFit Reference to Markersを実行。既存スケルトンがある場合はQuick Rigを使う。2) Generate Rigを実行。3) メッシュとリグを選択してBind。4) Animateパネルのコントロールで操作。必要に応じてRetargetでSource/Targetを指定しAuto Map、Retargetを実行。出力はFile > Export > Rigger Game RigまたはExportパネルから行う。

## 変更履歴

- 2026-12-31: 初回登録
