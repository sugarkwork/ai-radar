---
name: "Paper Vinyl"
genre: "3d-motion"
url: "https://github.com/Rain-dust/paper-vinyl"
repo: "Rain-dust/paper-vinyl"
license: "MIT"
stars: 168
language: "Python"
created: "2026-11-27"
updated: "2026-12-04"
forks: 19
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 11
size_kb: 14798
archived: false
flags: ["unverified"]
risk_notes: "投稿者のBlenderでの生成・レンダリングに関する説明は、確認したREADMEのThree.js制作手順では裏付けられない。README記載の機能・手順は独立した実行確認をしていないため、実用性・再現性は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Feljoy_ix/status/2130941674931343503"]
fetched_at: "2026-12-28T03:35:20.098142+00:00"
---

# Paper Vinyl

## 出来ること

- Three.jsで回転するレコード上のミニチュアアニメーションを制作するAgent Skill。盤面の地形・建築・小道具を回転に合わせて展開し、側面や背面を通る際の遮蔽、反射、光の変化を扱う。READMEには水面表現の制作・確認ガイド、ブラウザでの音声再生・シーク、フレーム抽出、動画書き出しの手順も記載されている。

## 目的・背景

- 音楽の拍や展開に合わせ、回転するレコード上に場面と動きを組み立てるための制作支援。READMEはThree.jsによる制作を説明している。投稿者が述べるBlender制作については、READMEから確認できない。

## 依存関係

- README記載のローカル試行ではPython 3.10以降、WebGL 2対応Chromium、PATHで利用できるFFmpegとFFprobeが必要。生成プロジェクトでrequirements.txtをインストールする手順がある。

## 実行条件

- README記載のCodex導入コマンドでスキルを追加し、新しいセッションで`$paper-vinyl`を呼び出す。ローカル試行はデモプロジェクトを生成し、依存関係を導入して`serve.py`を起動する。録音を使う場合は工程生成器の`--audio`と`--score`に録音と起音表を渡す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、対象プロジェクトで`npx --yes skills add Rain-dust/paper-vinyl --skill paper-vinyl --agent codex --copy --yes`を実行し、新しいCodexセッションで`$paper-vinyl`を呼び出す。ローカル試行では`python skills/paper-vinyl/scripts/new_project.py --demo --out ../paper-vinyl-study`でデモを生成し、生成先で`python -m pip install -r requirements.txt`、`python serve.py`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
