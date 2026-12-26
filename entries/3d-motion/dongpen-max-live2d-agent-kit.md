---
name: "Live2D Agent Kit"
genre: "3d-motion"
url: "https://github.com/dongpen-max/live2d-agent-kit"
repo: "dongpen-max/live2d-agent-kit"
license: "MIT"
stars: 9
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-10"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3378
archived: false
flags: ["unverified"]
risk_notes: "自動リギング、物理表現、整列精度などの効果はREADMEの作者説明で、独立した実機検証は未確認。requirements.txtの具体的な依存パッケージと各環境での再現性も、提供されたREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132490544903499852"]
fetched_at: "2026-12-26T15:39:15.613727+00:00"
---

# Live2D Agent Kit

## 出来ること

- READMEでは、1枚の二次元キャラクター立ち絵から部品画像を準備し、透明レイヤーを抽出してWebGL2のメッシュ変形プレビューに読み込むワークフローを説明している。内蔵デモキャラクターは5体。髪や衣服のばね物理、風のシミュレーション、衣服の着脱、頭部の回転や胴体ドラッグへの追従も機能として紹介されている。これらの効果はREADMEにある作者の説明で、独立実測ではない。

## 目的・背景

- Antigravity、Claude Code、Cursor、Codexなどのコーディングエージェント向けに、単一イラストからLive2D風のインタラクティブなキャラクター表示を作るワークフローとして公開されている。READMEはMITライセンスと記載している。

## 依存関係

- 内蔵キャラクターのプレビューは `viewer/` から `python -m http.server 8765` で起動でき、READMEではゼロ依存と説明されている。新規キャラクターのリギングには `pip install -r requirements.txt` を案内しているが、README本文には個別の依存パッケージ名は記載されていない。

## 実行条件

- 内蔵デモはPythonの簡易HTTPサーバーを起動し、ブラウザーでローカルのプレビューを開く手順。新規キャラクターの処理にはPython画像処理依存関係のインストールが必要とされる。外部画像生成APIをエージェントから使う場合は、任意で `IMAGE_API_BASE_URL`、`IMAGE_API_KEY`、`IMAGE_API_MODEL` を設定する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 内蔵デモを試す場合は `cd viewer` の後に `python -m http.server 8765` を実行し、ブラウザーからローカルサーバーを開く。新しいキャラクターを作る場合は、まず `pip install -r requirements.txt` を実行し、立ち絵をプロジェクト内に置いて、エージェントに `.agents/skills/live2d-auto-rig/SKILL.md` の手順に沿った処理を依頼する。READMEは `scripts/inspect_alignment.py` による視覚確認も案内している。

## 変更履歴

- 2026-12-26: 初回登録
