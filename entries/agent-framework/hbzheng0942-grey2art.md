---
name: "Grey2Art"
genre: "agent-framework"
url: "https://github.com/hbzheng0942/grey2art"
repo: "hbzheng0942/grey2art"
license: "MIT"
stars: 14
language: "Python"
created: "2026-11-02"
updated: "2026-11-03"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 73466
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132558744479564224"]
fetched_at: "2026-12-26T13:57:18.583985+00:00"
---

# Grey2Art

## 出来ること

- READMEによると、Grey2ArtはCodex、Claude Code、WorkBuddy向けのAgent Skillです。既存のプレイ可能なグレーボックスから複数のアートスタイルのプロトタイプを作るほか、ゲームの brief や参考資料からグレーボックスを先に作る手順も案内します。GodotまたはUnityで編集可能なシーンを組み立てる用途が説明されています。

## 目的・背景

- 同じゲームプレイを保ちながら複数のアート方向を比較し、垂直スライスや既存スタイルの別エリアへ展開するためのワークフローとしてREADMEに記載されています。READMEは、まず優先スタイルのプレイ可能なサンプルを完成させてから他のスタイルを進める方法を勧めています。

## 依存関係

- README記載の選択肢は、ローカルコマンド実行が可能なCodex、Claude Code、またはWorkBuddyです。制作時はPython 3.11以降、Blender、GodotまたはUnityをタスクに応じて使用します。画像処理にはPillow 13以降が必要と記載されています。新しい3Dモデルを生成する場合はLux3D、Meshy、Tripo、Rodin、Hi3Dからプロバイダーを選びます。

## 実行条件

- READMEのクイックスタートは、利用中のエージェントにリポジトリURLを渡してSkillをインストールする手順です。初回インストールにはPython不要と記載されています。制作タスクではローカルコマンド実行が必要で、Python 3.11以降を使う場合があります。グレーボックス作業は画像または3D生成アカウントなしでも行えるとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、利用中のエージェントに `Install the Grey2Art Skill from https://github.com/hbzheng0942/grey2art for my current agent.` と依頼します。インストール後、`Use greybox-to-multistyle-art to turn <project path> into a clay-style playable art prototype. Preserve gameplay, target <engine and device>, and keep the project editable.` のように、プロジェクト、スタイル、ゲームエンジン、対象デバイスを指定します。複数スタイルの場合、READMEは最初に一つのスタイルのサンプルを完成させる進め方を示しています。

## 変更履歴

- 2026-12-26: 初回登録
