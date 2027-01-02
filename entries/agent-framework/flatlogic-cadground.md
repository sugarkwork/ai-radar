---
name: "CADground"
genre: "agent-framework"
url: "https://github.com/flatlogic/cadground"
repo: "flatlogic/cadground"
license: "GPL-3.0"
stars: 238
language: "TypeScript"
created: "2026-11-07"
updated: "2026-12-28"
forks: 14
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 53
size_kb: 45837
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく紹介。実機での動作や成果物の精度は独立検証していない。READMEの提示範囲では依存関係の詳細や対応形式の全体、各形式の制約は確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139086363630907393"]
fetched_at: "2027-01-02T05:05:36.927063+00:00"
---

# CADground

## 出来ること

- READMEでは、CADgroundを実世界スキャン向けの3Dエージェント用ハーネスと説明している。エージェントはスキャン内を仮想ドローンで移動し、画像を撮って観察し、測定、編集可能なCAD形状の作成、元スキャンとの比較を行う。MCP経由でスキャン測定、CAD形状の作成・編集、結果比較のツールを提供し、利用者はエージェントの視点や測定結果を確認して修正を依頼できる。機能説明はREADMEの記述であり、独立した精度検証ではない。

## 目的・背景

- 実世界の場所を撮影したスキャンを作業環境として、エージェントがその中を調査し、測定やCAD作成を進めるための共同プロジェクト。OptelosとFlatlogicによるプロジェクトとREADMEに記載されている。

## 依存関係

- ローカル実行はNode.js 24とnpmが必要。ソースから実行する場合はGitも必要。エージェント接続にはMCPクライアントを利用でき、組み込みAIを使う場合はプロバイダー設定が必要。

## 実行条件

- `npx cadground@latest`で起動できる。付属のデモ例はインストール後オフラインで利用可能。ブラウザーでシーンを表示するにはWebGL2が動作する必要がある。ローカルプロジェクトは`~/CADground/projects`に保存される。READMEはNode.js 24を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 24とnpmを用意し、`npx cadground@latest`を実行する。ブラウザーでRoof inspectionまたはScaniverse roomを選び、Use this demoを押す。独自スキャンを使う場合は、メッシュを含む形式で撮影アプリから書き出し、プロジェクトに読み込んでScene to openを選択する。READMEはGLBを形状とテクスチャを一緒に持ち込む方法として案内し、PLY、PCD点群、E57測量データも開けると記載している。

## 変更履歴

- 2027-01-02: 初回登録
