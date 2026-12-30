---
name: "Realistic"
genre: "coding-agent"
url: "https://github.com/Haoming9527/realistic"
flags: ["unverified"]
risk_notes: "比較例やレビューによる改善効果はREADME上の作者説明で、独立検証は確認できていません。README記載の手順・機能説明として扱ってください。"
repo: "Haoming9527/realistic"
stars: 12
forks: 0
open_issues: 0
size_kb: 95742
language: "Python"
created: "2026-12-24"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dngzsn37461/status/2138185361503158312"]
fetched_at: "2026-12-30T16:41:35.835346+00:00"
---

# Realistic

## 出来ること

- READMEによると、コーディングエージェントから3Dの照明、マテリアル、カメラ移動を扱い、静止画・映像・インタラクティブなウォークスルー向けの編集可能なシーンを作成できます。Blender、Three.js、Unreal Engine 5、Godot 4の作例が掲載されています。

## 目的・背景

- 静止画で成立しても、カメラが動くと反射などの見え方が破綻する場合があります。READMEでは、繰り返し同じ視点でシーンを確認し、プロンプトや制作履歴を見ないレビュアーに画像を評価させ、見つかった問題を修正する流れを説明しています。効果や比較結果は作者の説明です。

## 依存関係

- READMEの標準インストール例ではNode.js 22.20以降を使います。Skills CLIを通じたインストール方法が記載されています。別手段の直接コピーではNode.js 18以降とされています。エージェントごとの追加条件は利用するホストに依存します。

## 実行条件

- プロジェクト内で `npx realistic install` を実行し、Skills CLIでエージェントを選択して、新しいセッションからスキルを呼び出します。Codexでは `$realistic`、Claude Codeでは `/realistic`、Cursorではスキルを選択する方法がREADMEに記載されています。独立した画像レビューには、画像入力を使って新しいレビュアーを起動できるホストが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.20以降のプロジェクトで `npx realistic install` を実行します。2. Skills CLIで利用するエージェントを選びます。3. 新しいエージェントセッションを開始し、Realisticを呼び出して、作りたいシーンや確認したい視点を指示します。4. 固定視点またはカメラ移動中の画像を確認し、独立レビューの指摘をもとに修正します。手順はREADME記載内容に基づきます。

## 変更履歴

- 2026-12-30: 初回登録
