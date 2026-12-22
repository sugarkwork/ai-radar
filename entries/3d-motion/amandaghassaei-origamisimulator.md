---
name: "OrigamiSimulator"
genre: "3d-motion"
url: "https://github.com/amandaghassaei/OrigamiSimulator"
repo: "amandaghassaei/OrigamiSimulator"
license: "MIT"
stars: 1423
language: "JavaScript"
created: "2017-02-23"
updated: "2026-10-13"
forks: 192
open_issues: 13
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 12569
archived: false
flags: ["unverified"]
risk_notes: "VR機能はREADMEで非推奨になっている可能性が示されています。実行環境や必要条件の詳細はREADMEに記載がありません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135273381742473474"]
fetched_at: "2026-12-22T23:16:59.078669+00:00"
---

# OrigamiSimulator

## 出来ること

- 折り線パターンを折りたたむシミュレーションを行います。折り線に働く力による平面シートの微小変位を反復的に解き、複数のGPUフラグメントシェーダーで並列実行するとREADMEは説明しています。折りたたみ率の調整、モデルの回転・拡大縮小、例の読み込み、SVG/FOLD形式のパターン読み込み、折りたたんだ状態のFOLD・STL・OBJ形式での保存に対応すると記載されています。

## 目的・背景

- Amanda GhassaeiがMITのGeometric Folding Algorithmsの最終プロジェクトとして制作したとREADMEに記載されています。折り紙を順番に折るのではなく、すべての折り線を同時に折るシミュレーションを目指しています。

## 依存関係

- READMEに挙げられている外部ライブラリはthree.js、svgpath、path-data-polyfill、FOLD、Earcut、cdt2d、numeric.js、CCaptureです。

## 実行条件

- READMEはブラウザー上のライブデモを案内していますが、対応ブラウザー、OS、必要なGPUなどの具体的な実行条件は記載していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ライブデモを開き、Examplesメニューからパターンを読み込みます。2. Fold Percentスライダーで折りたたみ率を調整します（100%は完全に折りたたまれた状態、0%は展開状態、-100%は山折り・谷折りの割り当てを反転した完全折りたたみ状態）。3. 必要に応じてドラッグで回転し、スクロールで拡大縮小します。独自パターンはSVGまたはFOLD形式で読み込み、File > Save Simulation as...から折りたたんだ状態をFOLD、STL、OBJ形式で保存できます。

## 変更履歴

- 2026-12-22: 初回登録
