---
name: "tripo-ar-figure"
genre: "3d-motion"
url: "https://github.com/nanocle/tripo-ar-figure"
repo: "nanocle/tripo-ar-figure"
license: "MIT"
stars: 1
language: "Python"
created: "2026-11-20"
updated: "2026-11-20"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 16
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:17:29.148898+00:00"
---

# tripo-ar-figure

## 出来ること

- VRMアバターとVRMAポーズから、台座付きフィギュアを作成してTripo Studioへアップロードするエージェント用Skill。READMEでは、メッシュ・マテリアル・テクスチャを各1つにしたGLBを作り、Tripo AppのARで配置できると説明している。

## 目的・背景

- VRMキャラクターを指定ポーズの台座付きフィギュアにし、Tripo AppのARで飾る用途。

## 依存関係

- README記載の必要条件はBlender 4.2以降、VRM Add-on for Blender拡張機能、Tripo Studioにログイン済みでエージェントが操作できるブラウザー。READMEはエージェントがパスワードを扱わないとしている。

## 実行条件

- フォルダー一式をエージェントのSkillフォルダーへ配置し、VRMファイルとVRMAポーズファイルを指定して依頼する。READMEにはClaude CodeとCodex向けの配置例がある。

対応言語: READMEには英語と日本語の説明・利用例がある。エージェントへの依頼文の対応言語範囲はREADMEから特定できない。（出典: https://github.com/nanocle/tripo-ar-figure）
日本語対応: READMEは日本語の利用説明と日本語の依頼例を掲載している。エージェントやTripo Studioの機能としての日本語対応範囲は不明。（出典: https://github.com/nanocle/tripo-ar-figure）

## 最短手順

- 1. `tripo-ar-figure`フォルダー一式をエージェントが読み込むSkillフォルダーへコピーする。2. `my.vrm`と`pose.vrma`を指定し、フィギュア化してTripoへアップロードするよう依頼する。READMEに記載された依頼例: “Use tripo-ar-figure to make a figure of `my.vrm` with `pose.vrma` and upload it to Tripo.”

## 変更履歴

- 2026-12-27: 初回登録
