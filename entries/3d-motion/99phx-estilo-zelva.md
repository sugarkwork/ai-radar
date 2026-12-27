---
name: "Estilo Zelva — animacao-cel-3d"
genre: "3d-motion"
url: "https://github.com/99phx/estilo-zelva"
repo: "99phx/estilo-zelva"
license: "unknown"
stars: 77
language: "Python"
created: "2026-12-09"
updated: "2026-12-13"
forks: 19
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 36880
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンス案内はLICENSE参照だが、ライセンス本文は確認できていない。A/B比較やレビュー結果はREADMEに記載された作者側の報告で、独立検証済みの結果ではない。制作方法の実用性・再現性も独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2131303383629713610"]
fetched_at: "2026-12-27T18:49:10.070676+00:00"
---

# Estilo Zelva — animacao-cel-3d

## 出来ること

- BlenderとPythonで、編集可能な3Dアニメーションシーンを生成する制作キットと手順を提供する。READMEは、キャラクターの動き、足跡、2Dレイヤーの顔、カメラ、照明、シーン、編集などのPythonモジュールを挙げている。方法には、最初の10〜15秒をパイロットとして制作し、複数のレビュー工程を通してから続きを作る流れが含まれる。

## 目的・背景

- コードでアニメーションを組み立て、修正後に同じコマンドでシーンを再生成する制作方法をまとめたプロジェクト。READMEでは、実写作品のレビューで得た指摘を番号付きルールに反映したと説明している。

## 依存関係

- キットの記載ではBlender 4.2以上（5.2でテスト）、Python 3.9以上、numpy、pillow、opencv-python、scipy、ffmpegが必要。新規キャラクター制作には画像生成サービスと自動リグ付き画像から3Dへのサービスが必要とされるが、付属例の実行には不要。ハイブリッド／suezモードはNode.jsとnpmを使い、ScultaはNode 18以上が必要と記載されている。

## 実行条件

- READMEのシーン生成例はPython 3.9以上とBlender 5.2を前提とし、必要ならBLENDER環境変数で実行ファイルの場所を指定する。例のコマンドは `python3 plugin/skills/animacao-cel-3d/scripts/laboratorio.py caramelo ../meu-caramelo`。生成した `cenas/Caramelo-V4.blend` をBlenderで開く。キットの依存関係欄にはBlender 4.2以上（5.2でテスト）とも記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得する。2. README記載のPython・Blender環境を用意する。3. `python3 plugin/skills/animacao-cel-3d/scripts/laboratorio.py caramelo ../meu-caramelo` を実行する。4. `../meu-caramelo/cenas/Caramelo-V4.blend` を開く。新規短編の開始例としては、`python3 plugin/skills/animacao-cel-3d/scripts/novo_projeto.py ~/meu-curta --exemplo vidro,objetos_sculta` が示されている。

## 変更履歴

- 2026-12-27: 初回登録
