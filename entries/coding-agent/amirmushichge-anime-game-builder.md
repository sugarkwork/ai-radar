---
name: "Anime Game Builder"
genre: "coding-agent"
url: "https://github.com/amirmushichge/anime-game-builder"
repo: "amirmushichge/anime-game-builder"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、APIメタデータもunknown。Three.js、Unreal Engine、Blender向けの内容は案内されているが、新規ゲームでの動作確認はREADME上で未実施とされている。 GitHub APIでライセンスを確認できていません。"
stars: 98
forks: 10
open_issues: 0
size_kb: 5153
language: "unknown"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2135522030531563825"]
fetched_at: "2026-12-23T05:38:16.269064+00:00"
---

# Anime Game Builder

## 出来ること

- 場所、時刻、そこで起きる不思議な出来事を題材に、Codexでプレイ可能な3Dの街を作るためのスキル。READMEによると、Unityの制作手順、アートディレクション、プレイテストに加え、Three.js、Unreal Engine、Blenderへの適用方法を案内する。ゲーム本体、モデル、エンジンパッケージは別配布。

## 目的・背景

- READMEでは、Unityのミステリー作品「Shiosaka」の場面を例に、街を印象づける画作りや、設定に合ったプレイヤーの体験を新作へ組み立てる狙いを説明している。

## 依存関係

- 利用者側でゲームプロジェクト、利用許可のあるツールとアセットを用意する。READMEに具体的な依存パッケージの一覧はない。

## 実行条件

- README記載の導入例は、プロジェクトのルートでリポジトリを `.agents/skills/anime-game-builder` にcloneし、新しいCodexセッションを開始してスキルを使う方法。スキルを読み込めないツールでは、`SKILL.md` と `references/engines.md` をプロジェクト指示として渡す方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、プロジェクトルートで `git clone https://github.com/amirmushichge/anime-game-builder.git .agents/skills/anime-game-builder` を実行し、新しいCodexセッションで `$anime-game-builder` を使う依頼を入力する。既存のUnityプロジェクトを使い、短いミステリーの舞台、調査対象、再訪時に変化する要素を指定する例が掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
