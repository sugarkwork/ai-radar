---
name: "Nock3D"
genre: "3d-motion"
url: "https://github.com/HeavenFYouMissed/nock3d"
flags: ["unverified"]
risk_notes: "READMEに記載された生成時間・例の結果・機能は作者による説明であり、独立した実機検証ではない。GLBの対応先としてBlender、Godot、Unreal、three.js、Unity（glTFast）が挙げられているが、README自身が「Our own tests open the file in three.js」と記載するのはthree.jsのみ。ゲーム向けの衝突判定、LOD、動くドアを含むワンクリック出力は開発中と記載されている。"
repo: "HeavenFYouMissed/nock3d"
stars: 8
forks: 3
open_issues: 0
size_kb: 71969
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2136948418484617225"]
fetched_at: "2026-12-27T06:01:31.596690+00:00"
---

# Nock3D

## 出来ること

- AIコーディングエージェントに指示して、コードとして読める3Dモデルやシーンを作成する。モデルの部品を選択して変更を指示でき、GLB出力やシーンの撮影にも対応するとREADMEは説明している。GLB出力先としてBlender、Godot、Unreal、three.js、Unity（glTFast）を挙げている。

## 目的・背景

- 3D制作をAIコーディングエージェントとの対話で行い、生成中のモデルを見ながら部品単位で変更するためのリポジトリ。READMEによると、作成物にはゲーム素材、機械部品、建物、歩き回れる3D世界などが含まれる。

## 依存関係

- READMEの開始手順では、NodeやChromeなどのプログラムが必要な場合にインストール前の確認を求めるよう案内している。セットアップ手順の詳細は `skills/nock3d/SKILL.md` を参照するよう記載されている。

## 実行条件

- READMEは、コマンドを実行できるAIエージェント（例としてClaude Code、Codex、Cursor）とローカルコンピューターでの利用を案内している。エージェント自身のトークンを使うとの記述がある。OS、必要なNode/Chromeの版、その他の具体的な実行条件は、提示されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Start here」にある指示を対応エージェントへ渡し、リポジトリをホームフォルダーへcloneし、`skills/nock3d/SKILL.md` の「Set it up」と「In the room」を実行する。READMEでは、必要に応じてリポジトリ内で `npm install` を許可するよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
