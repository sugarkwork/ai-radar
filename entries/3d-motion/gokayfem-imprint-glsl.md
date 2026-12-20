---
name: "Imprint GLSL"
genre: "3d-motion"
url: "https://github.com/gokayfem/imprint-glsl"
repo: "gokayfem/imprint-glsl"
license: "unknown"
stars: 63
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
forks: 6
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 90301
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/nagi_aiwatch/status/2134631600696807874"]
fetched_at: "2026-12-20T23:03:36.771115+00:00"
---

# Imprint GLSL

## 出来ること

- READMEによると、製品の未印刷映像にデザインを表面追従で投影し、動きに合わせた印刷表現をレンダリングする。例は缶、瓶、携帯ドライブ、チューブ、紙箱の5種類。独自アートワークは透明RGBA PNGで差し替えられる。

## 目的・背景

- 動く製品映像の各フレームで印刷位置と外観を揃え、小さな文字も確認できる映像を作ることを目的としている。これはREADMEに記載された目的・説明であり、独立した品質評価ではない。

## 依存関係

- README記載: Python 3.12、FFmpeg（libx264とffprobeを含む）、OpenGL 3.3以上のコンテキスト。headless環境では動作するEGLドライバーがあれば `GL_BACKEND=egl` を試す。依存パッケージは `requirements.txt` からインストールする。

## 実行条件

- READMEはApple silicon上のPython 3.12でテストしたと記載。レンダリングにはOpenGL 3.3以上が必要で、headless実行にはEGLドライバーが利用できる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/gokayfem/imprint-glsl.git`、`cd imprint-glsl`、`python3.12 -m venv .venv`、仮想環境を有効化し、`python -m pip install -r requirements.txt`、`python src/render.py --shots 1` を実行。出力例は `films/01-Riva.mp4`。独自の平面アートワークは8-bit RGBA PNGを用意し、README記載の `python src/pin.py --video plates/3.mp4 --track maps/3-track.json --art assets/relay.png --out out/relay.mp4` で適用する。

## 変更履歴

- 2026-12-20: 初回登録
