---
name: "WASD Engine"
genre: "coding-agent"
url: "https://github.com/WASDEngine/WASD-Engine"
repo: "WASDEngine/WASD-Engine"
license: "GPL-3.0"
stars: 54
language: "TypeScript"
created: "2026-11-05"
updated: "2026-12-27"
forks: 7
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 517849
archived: false
flags: ["unverified"]
risk_notes: "Blender・Godot等の機能や作例の効果はREADMEの説明に基づくもので、独立した動作確認・比較検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131977413991252330"]
fetched_at: "2026-12-27T04:51:02.917085+00:00"
---

# WASD Engine

## 出来ること

- READMEによると、WASD EngineはAIエージェントがGodot 4とBlenderを使い、ゲームのコードやモデル、テクスチャ等を制作し、ゲームを実行・プレイテスト・デバッグするためのデスクトップ用ハーネス。Blenderは3Dモデリング、リギング、アニメーションに使うと説明されている。READMEはPoly HavenのCC0 HDRI・PBRテクスチャ・3Dモデル、ambientCGのCC0 PBR素材やHDRIも紹介している。

## 目的・背景

- ゲーム制作の複数工程をエージェントが扱い、実行したゲームをプレイテストする開発環境を提供する。READMEは、アドオンを使うことで同一プロンプトで制作した作例の出力が改善すると主張しているが、その効果はREADMEの説明であり独立検証は確認していない。

## 依存関係

- README記載の構成要素はGodot 4、Blender、MakeHuman、アニメーションライブラリ。任意でUnreal Engine 5.9を利用できる。READMEにはACE Music、ElevenLabs、Nano Banana 3、Poly Haven、ambientCGも紹介されている。

## 実行条件

- READMEによると、デスクトップアプリはApple silicon搭載Mac（M1以降、macOS 13以降）またはIntel/AMD搭載64-bit Windows PCで動作する。Godot 4はアプリに含まれる。Unreal Engine 5.9利用時はApple silicon搭載MacとmacOS 14以降、またはWindows x64 PCが必要で、Epicのライセンス承諾後に取得するか、Epic Gamesから導入済みの5.9を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHub ReleasesからmacOSまたはWindows向けデスクトップアプリを入手し、起動後にGodotまたは任意のUnreal Engineを選ぶ。ゲームの内容をエージェントに指示し、Gameタブで実行・プレイする。ソースからの実行方法はREADME内の「Run from source」を参照。

## 変更履歴

- 2026-12-27: 初回登録
