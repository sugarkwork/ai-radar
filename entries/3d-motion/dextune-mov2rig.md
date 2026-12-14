---
name: "MOV2RIG"
genre: "3d-motion"
url: "https://github.com/dextune/mov2rig"
flags: ["unverified"]
risk_notes: "投稿者はAstra 6.3で一連の処理を行ったと述べているが、その実演と効果は独立検証されていない。READMEは4人のデモの検証録画が非公開とし、深度や隠れた関節は単眼映像からの推定としている。"
repo: "dextune/mov2rig"
stars: 100
forks: 18
open_issues: 1
size_kb: 1147
language: "Python"
created: "2026-12-13"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/dextune/status/2132030262678634696"]
fetched_at: "2026-12-14T16:32:30.834521+00:00"
---

# MOV2RIG

## 出来ること

- 公式READMEによると、1〜4人の動きを追跡し、動きをロボットまたはカスタムキャラクターへ移して、同期したMP4またはオフラインHTMLビューアーを出力する。READMEは、補正候補の確認や、書き出し前の品質確認機能も説明している。

## 目的・背景

- 動画の動作を3Dアニメーション化するエージェント向けプロジェクト。エージェントが映像を調べて使用ツールを選び、補正を判断し、完成アニメーションを元映像と照合する設計とREADMEに記載されている。

## 依存関係

- READMEのクイックスタートでは、Python 3.12、FFmpeg（libx264・AAC対応）、ffprobe、Node.js、npmを使用し、Pythonパッケージとしてnumpy、scipy、opencv-python-headless、ai-edge-litert、modernglを挙げている。依存物の導入手順はREADMEを参照。

## 実行条件

- READMEの例はLinux x86-64を対象とする。組み込みロボットMP4レンダラーにはOpenGL 3.3とEGL、オフラインビューアーにはWebGL2対応ブラウザーが必要。カスタムキャラクターのFBX出力にはBlender 4.3が必要で、カスタムキャラクターのMP4出力にはPlaywrightとChromiumも必要とされる。単眼映像からの深度・隠れた関節は推定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のLinux例では、作業フォルダーにdance.mp4を置き、リポジトリをcloneしてPython 3.12の仮想環境を作成する。README記載のpip/npm依存を導入後、同じ作業フォルダーから `python "$S/scripts/run.py" dance.mp4 take --formation --retry --format both` を実行する。追跡判断は `take/qa.json`、出力は `take/output/` で確認する。エージェントで使う場合はリポジトリ全体（SKILL.md、スクリプト、アセット、ガイドを含む）と元動画を渡す手順が記載されている。

## 変更履歴

- 2026-12-14: 初回登録
