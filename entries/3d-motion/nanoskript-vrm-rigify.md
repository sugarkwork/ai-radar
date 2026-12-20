---
name: "vrm-rigify"
genre: "3d-motion"
url: "https://github.com/nanoskript/vrm-rigify"
repo: "nanoskript/vrm-rigify"
stars: 137
forks: 14
open_issues: 4
size_kb: 8629
language: "Python"
created: "2022-11-21"
updated: "2026-07-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134683494697910479"]
fetched_at: "2026-12-20T22:14:22.462870+00:00"
---

# vrm-rigify

## 出来ること

- VRoid Studio製またはVRoidのボーン命名規則に従うVRM 0.x／1.0モデル向けに、BlenderのRigifyアーマチュアを生成する。Rigifyの制御ボーン名と衝突するモデルは非対応で、メッシュが生成リグに追従しない。

## 目的・背景

- VRMモデルをBlenderのRigifyでポージングするためのアドオン。生成後にメッシュを新しいアーマチュアの子に設定する。

## 依存関係

- Blender、VRM Add-on for Blender、Rigifyが必要。READMEではBlender 3.6.23〜5.1.2、VRM Add-on 2.20.54〜4.4.0でテストしたと作者が報告している。

## 実行条件

- READMEに従いVRMとRigifyを有効にし、Preferences > InterfaceでDeveloper Extrasを有効にする。アドオンはMITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesからvrm_rigify.zipを取得し、Preferences > Add-ons > Installで導入・有効化する。
2. VRMをインポートし、アーマチュアを選択する。
3. F3でGenerate Rigify armature for VRM modelを実行する。
4. 元のアーマチュア内のメッシュを選び、生成されたArmature.rigを追加選択してParent > Armature Deformを実行する。
5. 各メッシュのArmatureモディファイアを最上段に移動し、Pose Modeで操作する。

## 変更履歴

- 2026-12-20: 初回登録
