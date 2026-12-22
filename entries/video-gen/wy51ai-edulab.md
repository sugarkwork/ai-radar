---
name: "EduLab"
genre: "video-gen"
url: "https://github.com/wy51ai/edulab"
flags: ["unverified"]
risk_notes: "README記載の動画ナレーションは中国語。日本語ナレーションへの対応は添付READMEでは確認できない。"
repo: "wy51ai/edulab"
stars: 2492
forks: 527
open_issues: 14
size_kb: 28390
language: "JavaScript"
created: "2026-06-04"
updated: "2026-11-27"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 13
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134420487782699115"]
fetched_at: "2026-12-21T14:55:38.264803+00:00"
---

# EduLab

## 出来ること

- 立体幾何・解析幾何の問題から対話型解説ページを生成する。化学反応では分子の結合変化を3Dで表示し、反応式や原子数を確認できる。数学動画は問題文や画像から1920×1080の中国語音声付き解説を生成し、ブラウザーでプレビュー後、任意でMP4に書き出せるとREADMEは説明している。

## 目的・背景

- 問題の解法や反応過程を、図の操作や段階的なナレーションで説明する教育用スキル集。幾何では座標・ベクトルや円錐曲線の計算、化学では反応式の係数と原子対応の検証を利用する。

## 依存関係

- 幾何・化学の計算にはSymPyが必要。化学のRDKitは任意。READMEでは解析幾何にCanvasとKaTeX、化学の3D表示にThree.jsを使用すると説明している。動画の音声合成にはGLM-TTS、Doubao、MiniMax、edge-tts、macOSのsayが挙げられている。

## 実行条件

- Claude Codeプラグインまたはskills経由で導入できる。幾何・化学の生成例にはSymPyを読み込めるPython 3を使用する。コマンドラインの生成例はClaudeなしで利用できるとREADMEに記載されている。

対応言語: 数学動画の音声は中国語。handdrawnテンプレートには中国語・英語の字幕が記載されている。（出典: https://github.com/wy51ai/edulab）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨導入コマンドは `npx skills add wy51ai/edulab`。立体幾何のCLI例では、SymPyがなければ `python3 -m pip install sympy` を実行し、リポジトリ内の `skills/edu-solid-geometry` に移動して `python3 scripts/generate.py cube ./cube.html` を実行する。生成されたHTMLをブラウザーで開く。

## 変更履歴

- 2026-12-22: 初回登録
