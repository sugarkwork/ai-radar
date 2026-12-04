---
name: "Blender GameRig"
genre: "3d-motion"
url: "https://github.com/SAM-tak/BlenderGameRig"
repo: "SAM-tak/BlenderGameRig"
license: "GPL-3.0"
stars: 114
language: "Python"
created: "2018-10-18"
updated: "2026-11-27"
forks: 15
open_issues: 4
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 2763
archived: false
flags: ["unverified"]
risk_notes: "READMEのUnity向けFBX設定例はBlender 2.80とUnity 2019.1の組み合わせについての記述です。現在のバージョンで同じ結果になるかは資料から確認できません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2126911535213576228"]
fetched_at: "2026-11-30T10:34:25.251018+00:00"
---

# Blender GameRig

## 出来ること

- Blender向けのゲーム／リアルタイムコンテンツ用リギングフレームワークです。READMEによると、元のボーン名を変えず、元のボーン階層に変形ボーンを追加したりボーンを挿入したりせずにリグを生成します。IK/FKブレンディング、複数の顔を扱うリグ、制約付きメタボーンの結果と独自の結果とのブレンドに対応すると説明されています。

## 目的・背景

- Rigifyを基にしたハードフォークとして開発され、ゲームやリアルタイムコンテンツ向けに、元のボーン階層を保つリグを提供するとREADMEは説明しています。

## 依存関係

- READMEには必要なBlenderのバージョンや追加依存関係の記載がありません。

## 実行条件

- Blenderのアドオンとしてインストールして有効化します。メタリグを追加・調整し、Armature Propertiesの「Generate New Rig」でリグを生成します。再生成時は、上書き対象のリグが現在のコレクションにあることを確認するようREADMEに注意があります。

対応言語: READMEは英語版と日本語版を案内しています。READMEから確認できるのは説明資料の言語であり、リグ機能の対応言語についての記載はありません。（出典: https://github.com/SAM-tak/BlenderGameRig）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: Releases Pageからインストール用ZIPを取得し、BlenderのPreferencesで「Install...」からZIPを選択してアドオンをインストール、有効化します。Object ModeでAdd → Armature → GameRigからメタリグを追加し、キャラクターに合わせて調整した後、Armature Propertiesの「Generate New Rig」を実行します。

## 変更履歴

- 2026-12-04: 初回登録
