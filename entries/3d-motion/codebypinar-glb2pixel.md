---
name: "glb2pixel"
genre: "3d-motion"
url: "https://github.com/CodeByPinar/glb2pixel"
flags: ["unverified"]
risk_notes: "READMEの機能説明・効果と掲載デモは作者による記述で、独立した動作確認は未実施。リポジトリのライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "CodeByPinar/glb2pixel"
stars: 9
forks: 1
open_issues: 0
size_kb: 124542
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138062761800458699"]
fetched_at: "2026-12-30T17:47:29.590341+00:00"
---

# glb2pixel

## 出来ること

- READMEによると、リグ付きGLB、FBX、BlenderモデルをBlenderで複数方向からレンダリングし、共通パレットのピクセルアート素材に変換する。アトラス、クリップ別シート、JSON、プレビューGIFなどを出力でき、Godot 4向けのSpriteFramesリソース、キャラクターシーン、移動スクリプトも生成できる。対応ビューはiso8、iso4、topdown4、topdown8、side2。

## 目的・背景

- 作者は、同じ3Dモデルを各方向から描画することで、方向やフレーム間のキャラクターの一貫性、非対称な見た目の維持、クリップ間で共通のスケールと足元ピボットを得られると説明している。作者自身が挙げる制約は、仕上がりが手描き風ではなく、整ったレンダリング調のピクセルアートになりやすいこと。これらはREADMEに記載された説明で、独立評価ではない。

## 依存関係

- README記載の要件はBlender 4.2以降、Python 3.10以降、Pythonパッケージnumpyとpillow。Godot出力の利用にはGodot 4.xが必要。

## 実行条件

- READMEには、BlenderがPATHにない場合は--blenderで実行ファイルを指定するか、BLENDER環境変数を設定する方法が記載されている。Godotプロジェクトの初期化を含む例では、Godot 4.xで生成されたプロジェクトを開いて実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `pip install numpy pillow` で依存パッケージを入れ、`python scripts/glb2pixel.py hero.glb --name hero --view iso8 --cell 64 --frames 8 --godot path/to/your_project` を実行する。Godot用のデモプロジェクトを初期化する例は `python scripts/glb2pixel.py samples/mina.glb --name mina --godot demo_project --init-project`。READMEには `samples/mina.glb` を生成するBlenderコマンドも掲載されている。

## 変更履歴

- 2026-12-30: 初回登録
