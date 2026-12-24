---
name: "Midnight Pagoda Archive"
genre: "other"
url: "https://github.com/dominonotesexpert/pixel-midnight-pagoda"
repo: "dominonotesexpert/pixel-midnight-pagoda"
license: "MIT"
stars: 0
language: "HTML"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 45477
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能、修正内容、生成物は作者の説明。実機での動作、効果、ローカル再現性は独立確認していない。README記載のモデル識別子や関連プロジェクトの仕様も、このリポジトリの手順からは独立確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100871221981318"]
fetched_at: "2026-12-24T23:16:01.333777+00:00"
---

# Midnight Pagoda Archive

## 出来ること

- READMEでは、480×270のピクセル画面を4倍整数拡大し、6レイヤー構成のブラウザー向けリアルタイム照明・影ラボを提供すると説明している。5種類の表示モード、レイヤー別の表示切替、提灯のマウス操作、ディザスライダーの操作を挙げている。

## 目的・背景

- 静止したコンセプト画像を基に、法線・深度・修復背景・歩行スプライトを用いたピクセル表現の照明、影、物理表現を組み立て、表示モードやレイヤーを切り替えながら確認できる実験台とチュートリアル動画を作る構成。READMEは作者による説明で、挙げられた不具合修正や見た目の効果は独立実測ではない。

## 依存関係

- READMEのローカル再構築手順では、マップの再生成とブラウザーラボ構築にPython 3とPillowを使用し、動画・音声の再レンダリングにNode.jsとFFmpegを使用する。

## 実行条件

- READMEによると、公開デモはブラウザーで直接開け、インストール不要。ローカル再構築はPython 3環境でPillowをインストールしてスクリプトを実行する。動画等の再レンダリングはvideoディレクトリでnpm install後にrender-all.shを実行する手順。各環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開ラボはREADME記載のデモURLをブラウザーで開く。ローカルで再構築する場合は、`pip install pillow`、`python3 scripts/bake_pagoda_pipeline.py`、`python3 scripts/build_pagoda_web_lab.py`を実行する。動画・音声の再レンダリング手順は`cd video`、`npm install`、`./render-all.sh`。

## 変更履歴

- 2026-12-24: 初回登録
