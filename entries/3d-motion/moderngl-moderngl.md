---
name: "ModernGL"
genre: "3d-motion"
url: "https://github.com/moderngl/moderngl"
repo: "moderngl/moderngl"
stars: 2379
forks: 242
open_issues: 2
size_kb: 10541
language: "C"
created: "2016-03-03"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 71
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133526536619803035"]
fetched_at: "2026-12-25T06:40:18.561197+00:00"
---

# ModernGL

## 出来ること

- PythonからOpenGLを操作し、GPUバッファやテクスチャを扱える。OpenGL 4.3または対応するARB拡張では、コンピュートシェーダー、ストレージバッファ、ストレージイメージ、間接描画を利用できるとREADMEに記載されている。

## 目的・背景

- OpenGLの操作モデルを維持しつつ、定型処理を減らし、事前に確認可能な項目を検査するPython APIを提供する。

## 依存関係

- READMEではModernGL自体に依存パッケージはなく、ビルドにOpenGLのヘッダーやライブラリは不要とされる。ウィンドウを使う場合はpygame-ce、pyglet、glfwなどから選択する。サンプル実行にはexamples/requirements.txtを使用する。

## 実行条件

- README記載の対応範囲はPython 3.11〜3.15で、free-threadedビルドを含む。OpenGL 3.3 coreが必要。ヘッドレス描画にはmoderngl.loader(headless=True)を使用できる。PyodideとWebGL2によるブラウザー実行も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのインストール例は `pip install --pre moderngl`。付属の三角形描画サンプルは `git clone https://github.com/moderngl/moderngl.git`、`cd moderngl`、`pip install -e . -r examples/requirements.txt`、`python examples/hello_triangle.py` の順で実行する。

## 変更履歴

- 2026-12-25: 初回登録
