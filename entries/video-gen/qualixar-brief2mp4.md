---
name: "brief2mp4"
genre: "video-gen"
url: "https://github.com/qualixar/brief2mp4"
repo: "qualixar/brief2mp4"
license: "MIT"
stars: 146
language: "Python"
created: "2026-11-14"
updated: "2026-12-12"
forks: 26
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 34850
archived: false
flags: ["unverified"]
risk_notes: "実機での動作・再現性は未確認。READMEに記載された機能・作例は作者側の説明で、独立した検証結果ではない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/CY160909/status/2122979174440693961"]
fetched_at: "2026-12-23T21:18:26.226874+00:00"
---

# brief2mp4

## 出来ること

- READMEによると、文章の制作要件からMP4動画を作成し、寸法・長さを測定して実際のフレームを確認、要件ごとの検査結果をREPORT.mdにまとめる。READMEはモーショングラフィックス、解説動画、ドキュメンタリー、短尺動画、3Dアニメーションなどの作例・用途も挙げている。これらはREADME上の説明であり、独立検証済みの結果ではない。

## 目的・背景

- READMEでは、動画の長さ、画面サイズ、画面上に表示する文言、タイミング、「完了条件」をbriefに書き、要件ごとの測定値または静止画で確認できる成果物を得る設計として説明している。

## 依存関係

- READMEによると、エージェントがHTMLとGSAP、Three.js、Blender Pythonで動画をコードとして作成し、ローカルでレンダリングした後ffmpegで仕上げる。個々の依存関係の導入方法・バージョンは、提供されたREADME本文では確認できない。

## 実行条件

- READMEはClaude CodeとCodex向けのagent skillと説明し、macOS・Windows・Linux対応を掲げている。READMEに示された実行例は `python3 plugin/skills/brief2mp4/scripts/film.py run --project my-film`。必要な環境構築条件や、この環境での実行可否は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示されたコマンド例は `python3 plugin/skills/brief2mp4/scripts/film.py run --project my-film`。READMEの例ではBRIEF.mdからfinal.mp4を作成する。実行前の導入手順やbriefの準備手順は、提供されたREADME本文では確認できない。

## 変更履歴

- 2026-12-23: 初回登録
