---
name: "SNOW GLOBE"
genre: "3d-motion"
url: "https://github.com/anstapnever/snow-globe"
repo: "anstapnever/snow-globe"
license: "MIT"
stars: 3
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 41881
archived: false
flags: ["unverified"]
risk_notes: "投稿にある4ファイルのThree.jsスターターキットは、READMEの説明・レイアウトから確認できない。README記載の制作数値やRTX 3060 Tiでの所要時間は作者の報告で、独立実測ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136051040973979959"]
fetched_at: "2026-12-24T22:19:41.048637+00:00"
---

# SNOW GLOBE

## 出来ること

- READMEでは、Blender 5.2 CyclesとPythonで、720フレーム・24 fps・1920×1080の30秒アニメーションをコードから制作する構成を紹介。キャラクター、部屋、町、雪、音をコードで作り、各フレームを時間の純粋関数として扱うため、任意順でレンダリングでき、中断後の再開も可能と説明している。

## 目的・背景

- 動画・画像生成モデルを使わずに、ショット、動き、音をコードで作った短編作品と制作方法を公開。READMEはプロンプトを使った独自作品の制作手順も案内している。

## 依存関係

- README記載の実行要件はBlender 5.2、Python 3.11以降、ffmpeg、GPU。追加のPythonパッケージはrequirements.txtをpipでインストールする手順が示されているが、パッケージの内訳はREADME本文にない。

## 実行条件

- READMEの手順は、空のフォルダーでClaude Code上のOpus 5.6にPROMPT.mdを入力し、Blender 5.2、Python 3.11以降、ffmpeg、GPUを用意して実行するもの。`pip install -r requirements.txt`の後、`python render.py --draft`でドラフト、`python render.py`で本レンダーを行う。BlenderがPATHにない場合は`--blender`でパスを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender 5.2、Python 3.11以降、ffmpeg、GPUを用意する。2. リポジトリのPROMPT.mdをOpus 5.6を使うClaude Codeに入力する。3. `pip install -r requirements.txt`を実行し、`python render.py --draft`でドラフトを確認してから`python render.py`でレンダリングする。

## 変更履歴

- 2026-12-24: 初回登録
