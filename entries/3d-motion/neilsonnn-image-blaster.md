---
name: "image-blaster"
genre: "3d-motion"
url: "https://github.com/neilsonnn/image-blaster"
repo: "neilsonnn/image-blaster"
license: "MIT"
stars: 12757
language: "TypeScript"
created: "2026-04-21"
updated: "2026-05-15"
forks: 1312
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19969
archived: false
flags: ["unverified"]
risk_notes: "「5分未満で作成」という所要時間はREADMEの主張で、独立確認されていない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120121108020281426"]
fetched_at: "2026-11-28T16:25:17.331246+00:00"
---

# image-blaster

## 出来ること

- READMEによると、入力画像から、動的オブジェクトの3Dモデル（.glb、.obj）、静的環境のGaussian splat（.spz）、環境音とオブジェクト別の物理効果音（.mp3）を生成する。Unity、Unreal、Godot、Blender、3ds Max、Maya、Three.js、Electronへの組み込み例も挙げている。

## 目的・背景

- 画像をもとに、3D制作の出発点となる環境を作成するツール。READMEは環境を5分未満で作成できると述べているが、所要時間は独立確認されていない。

## 依存関係

- README記載のQuickstartではClaudeを起動し、World LabsとFALのAPIキーを用意する。生成モデルとしてWorld Labs Marble（marble-1.1）、画像編集用nano-banana（既定）またはgpt-image-2、FAL経由のHunyuan 3D、音生成用ElevenLabs SFXを挙げている。各サービスの料金や利用条件はREADMEからは確認できない。

## 実行条件

- ターミナルでリポジトリをcloneし、Claudeをインストールして起動する。World LabsとFALのAPIキーをClaudeに渡し、画像をinput/に置いて、各段階で確認するよう依頼する。Hunyuanの設定にはface count（既定50000）、PBR（既定true）、生成タイプ（既定Normal）、LowPoly時のポリゴンタイプ（既定triangle）がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1) `git clone https://github.com/neilsonnn/image-blaster` 2) `cd image-blaster` 3) Claudeをインストールして`claude`を起動 4) World LabsとFALのAPIキーを用意 5) 画像を`input/`に置き、Claudeに「blast it and confirm each step with me」と依頼する。

## 変更履歴

- 2026-12-04: 初回登録
