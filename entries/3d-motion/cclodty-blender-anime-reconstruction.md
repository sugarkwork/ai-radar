---
name: "blender-anime-reconstruction"
genre: "3d-motion"
url: "https://github.com/cclodty/blender-anime-reconstruction"
repo: "cclodty/blender-anime-reconstruction"
license: "MIT"
stars: 10
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
forks: 3
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 63086
archived: false
flags: ["unverified"]
risk_notes: "成果や所要時間・評価はREADME記載の個別試行に基づく報告で、一般的な再現性は未確認。記載上、制作対話は以前のモデル制作経験を持ち、完全に隔離されたテストではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136552561226256526"]
fetched_at: "2026-12-26T04:23:06.257588+00:00"
---

# blender-anime-reconstruction

## 出来ること

- 設定図を参照して編集可能なBlenderキャラクターを制作し、.blend、GLB、単体HTMLのプレビューを用意するためのAIスキルとツール群。READMEはClaude CodeとCodexでの利用を案内している。表情の作成・調整や、BlenderとGLBを開き直して表情を確認する手順も説明。リポジトリには羽澄の設定図、モデル、オフラインプレビューの配布物が含まれる。

## 目的・背景

- 複数視点のキャラクター設定図から、編集可能な3Dキャラクターを組み立て、モデルと確認用プレビューを作るワークフローを再利用できる形にまとめる。READMEでは複数キャラクターでの試行結果、制約、検査方法を報告している。

## 依存関係

- README記載: Claude CodeまたはCodex、Blender、Python 3.10以上、Node 18以上。Pythonパッケージはpillow、numpy、scipy、Nodeパッケージはthree@0.172とplaywright-core。撮影ツールはPCにあるEdgeまたはChromeを利用すると記載。

## 実行条件

- README記載の導入手順は、リポジトリ内のblender-anime-reconstructionフォルダをClaude CodeまたはCodexのスキルフォルダへコピーし、依存パッケージをインストールする構成。Blender 5.2で試したと記載。利用時は設定図をフォルダに置き、Claude Codeでは/blender-anime-reconstruction、Codexでは$blender-anime-reconstructionに続けて指示する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、blender-anime-reconstructionフォルダを利用するエージェントのスキルフォルダへコピー。2. `pip install pillow numpy scipy` と `npm install three@0.172 playwright-core` を実行。3. 設定図をフォルダにまとめ、Claude CodeまたはCodexからスキル名と入力フォルダを指定して制作を依頼する。READMEは全身の正面・側面・背面・斜面、頭部や髪・衣装・装飾の資料、身長・用途・表情などの指示を推奨している。

## 変更履歴

- 2026-12-26: 初回登録
