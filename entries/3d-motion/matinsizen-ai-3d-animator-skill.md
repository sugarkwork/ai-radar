---
name: "Pro 3D Animator — AI Agent Skill"
genre: "3d-motion"
url: "https://github.com/matinsizen/ai-3d-animator-skill"
repo: "matinsizen/ai-3d-animator-skill"
license: "MIT"
stars: 116
language: "Python"
created: "2026-11-04"
updated: "2026-12-17"
forks: 24
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 3910
archived: false
flags: ["unverified"]
risk_notes: "READMEの「professional-grade」「zero manual touch-ups」などの品質・成果に関する記述は作者の説明で、独立検証はしていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2124994149216649703"]
fetched_at: "2026-12-27T17:52:02.264713+00:00"
---

# Pro 3D Animator — AI Agent Skill

## 出来ること

- READMEによると、Claude CodeやChatGPTなどのエージェントが参照する制作ガイドとして、Three.jsまたはBlenderでのモデル・シーン制作、キャラクターアニメーション、カメラ演出、スタイル指定、効果音の設計、出力前チェックの手順を扱います。人型、猫、ジェット機、ロボット、車のサンプルモデルと、両パイプライン用の例が含まれると説明されています。

## 目的・背景

- 作者は、AIによる3D制作で動きや演出を組み立てる際のガイドとして、制作工程、アニメーション原則、カメラ、音響、品質確認をまとめたAgent Skillを公開しています。READMEでは、これは一度の指示で完成映像を作る仕組みではなく、エージェントが読む知識パッケージとして説明されています。

## 依存関係

- READMEではSkill自体の実行に依存関係は不要とされています。Three.js側は現代的なブラウザーで利用でき、ヘッドレス動画出力にはNodeとPlaywrightが任意で必要と説明されています。Blender側はBlender 3.6以降が必要です。

## 実行条件

- Claude Code / Claude Desktopではリポジトリを `~/.claude/skills/pro-3d-animator` にcloneし、3Dアニメーションの依頼を伝える手順がREADMEにあります。他のエージェントではリポジトリのフォルダーをワークスペースへコピーし、`SKILL.md` を読んで指示に従うよう伝えます。Blenderテンプレートは `blender -b -P …` で実行する説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code / Claude Desktop向け手順は `git clone https://github.com/matinsizen/ai-3d-animator-skill.git ~/.claude/skills/pro-3d-animator`。導入後、被写体・尺・スタイルなどを指定して制作を依頼します。他のエージェントではフォルダーをワークスペースへコピーし、`SKILL.md` を読んでタスクを実行するよう伝えます。

## 変更履歴

- 2026-12-27: 初回登録
