---
name: "Blender Procedural Animation Skill"
genre: "3d-motion"
url: "https://github.com/remi-kailli/blender-procedural-animation-skill"
repo: "remi-kailli/blender-procedural-animation-skill"
license: "unknown"
stars: 70
language: "Python"
created: "2026-12-03"
updated: "2026-12-03"
forks: 8
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 13742
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。作者報告の制作時間・品質・作例の再現性は独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/CY160909/status/2129336009062007276"]
fetched_at: "2026-12-06T10:34:29.510175+00:00"
---

# Blender Procedural Animation Skill

## 出来ること

- Markdownのエージェントスキル群により、BlenderをPythonで操作して、キャラクターや背景の構築、リギング、動作、カメラ、リップシンク、レビュー、編集・納品までの短編3Dアニメーション制作を支援する。READMEは、Octet作例でSDF風の形状ブレンド、ポーズ間補間、数値的なポーズ探索、接触距離の測定、Rhubarb Lip Syncによる口形同期、低負荷プレビューを用いたと説明している。

## 目的・背景

- READMEによると、汎用的な制作方法を9つのスキルに分け、工程・品質ゲート・確認項目を提供する。Octet作例は方法の利用例で、作例固有の選択（SDF風ブレンド、Rhubarb、色調や許容値など）はスキルの一般ルールではないと明記されている。

## 依存関係

- READMEに記載された実行例は `blender -b --factory-startup -P robot.py`。Octet作例ではBlender 5.3、Cycles、NumPy、Rhubarb Lip Syncを使用したと記載されている。これらの作例固有の構成が全利用者に必須かはREADME抜粋から確認できない。

## 実行条件

- READMEはHermes Agent向けに作成され、SKILL.md対応エージェントとしてClaude Codeなどでも動作すると説明している。BlenderをバックグラウンドモードでPythonスクリプト実行する例がある。Octet作例の報告条件はBlender 5.3、Cycles、1920×1080、24fps、64 spp、RTX 3070。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の工程概要：1) キャラクターの表情・ポーズ資料、正面や側面などのターンアラウンド、目標レンダーを用意する。2) BlenderのPythonスクリプトでキャラクターとシーンを構築し、`shot.blend` を保存する。3) 音声をWAVにし、Rhubarbで viseme を生成して、台詞ごとのビートシートを作る。4) 各ビートのキーとなるポーズを最終カメラで静止画確認し、低サンプル・半解像度のプレビューを先に作る。README抜粋は後続工程の途中で終わっているため、全工程の詳細は確認できていない。

## 変更履歴

- 2026-12-06: 初回登録
