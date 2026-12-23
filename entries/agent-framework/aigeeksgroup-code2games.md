---
name: "Code2Games"
genre: "agent-framework"
url: "https://github.com/AIGeeksGroup/Code2Games"
flags: ["unverified"]
risk_notes: "README記載の手順と出力は独立に実行検証していない。ライセンスは確認できていない。DashScopeのAPIキー、Blender 4.2、Hunyuan3D 2.1、アクティブカメラ付きCode2Worldsシーン、アニメーション付きヒューマノイドFBXが必要とREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
repo: "AIGeeksGroup/Code2Games"
stars: 92
forks: 13
open_issues: 0
size_kb: 404551
language: "Python"
created: "2026-09-15"
updated: "2026-10-17"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122751625962164492"]
fetched_at: "2026-12-23T04:34:26.079519+00:00"
---

# Code2Games

## 出来ること

- 公式READMEによると、自然言語のゲーム意図とCode2Worldsのシーンから、エージェントパイプラインでゲーム世界とゲームプレイ動画を生成する。シーン分析とゲームプレイ計画、アセット生成・配置、NPC配置、Blenderでのステージング、ゲームプレイ経路・モーション・追従カメラ・レンダリングを扱い、gaming_world.blendとgameplay.mp4を出力する。これらはREADMEが説明する機能であり、独立した動作確認結果ではない。

## 目的・背景

- READMEでは、コーディングエージェントを用いたゲーム世界生成のためのリポジトリと説明されている。README記載の論文は「Code2Games: Enabling Coding Agents for Gaming World Generation」。

## 依存関係

- READMEでは、Blender 4.2、Hunyuan3D 2.1（ローカル導入またはGradioサービス）、DashScopeの参照画像生成用API設定、およびアクティブカメラ付きCode2Worlds生成済み.blendシーンを挙げている。Python依存関係はrequirements.txtから導入する。Blenderが提供するbpyとmathutilsはpipでインストールしないよう記載されている。NPCにはアニメーション付きヒューマノイドFBXが必要。

## 実行条件

- READMEのQuick StartはPython 3.11のconda環境を作成し、requirements.txtをインストールする手順を示す。DashScopeのDASHSCOPE_API_KEYとDASHSCOPE_BASE_URL、任意のCODE2GAMES_VLM_MODEL等を環境変数に設定し、HUNYUAN_BACKENDはgradio（既定）またはlocalを指定する。ローカル利用ではHUNYUAN3D_REPOとHUNYUAN3D_MODEL_PATHを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) リポジトリをcloneし、Python 3.11のconda環境を作って有効化、requirements.txtをインストール。2) Blender 4.2、Hunyuan3D 2.1、アクティブカメラ付きCode2Worlds .blendシーンを用意。3) Mixamo等で歩行・走行アニメーション付きのヒューマノイドFBXを用意し、必要に応じてIn Placeを有効にしてWith Skinでダウンロード。標準パスはassets/mixamo/mixamo_run.fbx。4) 環境変数を設定し、bash scripts/generate_gaming_world.sh "/path/to/code2worlds/scene.blend" "ゲーム意図のプロンプト" "assets/mixamo/mixamo_run.fbx" "monster_hunt" を実行。README例では出力先はoutput/game_staging/monster_hunt/gameplay_output/gaming_world.blendとgameplay.mp4。

## 変更履歴

- 2026-12-23: 初回登録
