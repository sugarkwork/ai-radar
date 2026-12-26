---
name: "LLM-Assisted 3D Reconstruction in Blender for Digital Preservation"
genre: "coding-agent"
url: "https://github.com/Mistral-Yu/llm-assisted-3d-reconstruction-in-blender"
repo: "Mistral-Yu/llm-assisted-3d-reconstruction-in-blender"
license: "MIT"
stars: 30
language: "Python"
created: "2026-12-10"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 38
commit_cadence: "daily"
commits_90d: 38
size_kb: 17536
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する機能・手順の登録です。個別環境での再現性や、再構成結果の品質・精度は独立検証していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2133046206469390532"]
fetched_at: "2026-12-26T05:35:03.883075+00:00"
---

# LLM-Assisted 3D Reconstruction in Blender for Digital Preservation

## 出来ること

- 複数角度の写真やスキャン、利用可能な3D情報を手がかりに、Blenderで編集可能な形状とマテリアルを作るためのエージェント向けSkillです。対応する写真とレンダーを複数視点で比較し、形状のシルエットなどを確認する手順も案内します。これはREADMEに記載された機能説明で、個別の成果物の精度を独立に確認したものではありません。

## 目的・背景

- 写真・スキャンと編集可能な再構成を3D記録として残し、視点変更や空間内の比較を可能にすることを目的としています。READMEでは、写真を個別に見るだけでは見落としやすい奥行きや摩耗などを調べられる可能性、およびLLM支援による観察の違いを探る目的が説明されています。

## 依存関係

- エージェントがローカルファイルを扱えることが前提です。既定の手順はBlender CLIのバックグラウンド実行を使い、開いたBlenderセッションで作業する場合はBlender MCPが任意です。単体PythonヘルパーにはPython 3.10以降と所定のパッケージが必要です。カメラ姿勢の再構成やCOLMAPモデル変換ではCOLMAP、任意のワークフローではOpenMVSまたはtexreconを追加します。

## 実行条件

- READMEではCounterサンプルとヘルパーをBlender 5.3で確認したと記載しています。Blender CLIを使う既定ワークフローのほか、Blender MCPによる開いたセッションでの作業も可能と説明されています。OS別のツール設定案内がありますが、ここで確認できるREADME本文だけでは各OSの詳細条件までは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリ内の `skills/llm-assisted-3d-reconstruction` をエージェントのSkillディレクトリへ導入します。2. 参照写真の場所、任意のカメラデータ・図面・寸法、再構成対象と範囲、出力先、用途を指定します。3. 利用可能な別角度写真や識別情報・資料を調べて `research/` に出典URLや推定を記録させます。4. Blenderで編集可能なシーンを作成し、利用可能なら未使用の視点やスケールを使って確認します。5. レンダーと写真を比較して修正し、blendファイル、代表レンダー、ワイヤーフレーム、UV確認結果、未解決点をまとめます。

## 変更履歴

- 2026-12-26: 初回登録
