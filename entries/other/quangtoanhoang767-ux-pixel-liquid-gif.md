---
name: "Pixel Liquid GIF"
genre: "other"
url: "https://github.com/quangtoanhoang767-ux/pixel-liquid-gif"
repo: "quangtoanhoang767-ux/pixel-liquid-gif"
license: "MIT"
stars: 19
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 2719
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136628069947580904"]
fetched_at: "2026-12-26T04:31:08.575533+00:00"
---

# Pixel Liquid GIF

## 出来ること

- 純Pythonで64×64のピクセルグリッドに液体アニメーションを描画し、nearest-neighborで拡大してGIFを生成する。READMEには100個のプリセットと、容器・動き・効果・パレットを組み合わせたカスタム生成が記載されている。ビルド用スクリプトはPNGアトラスと、カテゴリ絞り込み・検索付きのHTMLギャラリーを出力する。

## 目的・背景

- READMEでは、ゲーム向けに使える液体アニメーション素材を提供するプロジェクトとして説明されている。

## 依存関係

- README記載のローカルCLIではPython 3.10以降とnumpy、Pillowを使用する。

## 実行条件

- ローカルCLIはリポジトリをcloneし、`skills/pixel-liquid-gif`へ移動して`pip install numpy pillow`を実行する手順。GIF生成は`scripts/liquid_engine.py`、アトラスとギャラリー生成は`scripts/build_sheets.py`を使う。

対応言語: READMEの文書言語として英語、中国語（簡体字）、日本語の版がリンクされている。生成機能の自然言語対応を示す情報ではない。（出典: https://github.com/quangtoanhoang767-ux/pixel-liquid-gif）
日本語対応: READMEの日本語版がリンクされている。GIF生成機能が日本語入力を受け付けるかは、ローカルCLIの記載からは該当せず、OhMyGameエージェント経由の対応も不明。（出典: https://github.com/quangtoanhoang767-ux/pixel-liquid-gif）

## 最短手順

- `python scripts/liquid_engine.py --id 001 022 055 --out ./output`で指定プリセットを生成する。カスタム生成は`--custom`に`--vessel`、`--motion`、`--effect`、6色を指定し、`--out`で出力先を指定する。`python scripts/build_sheets.py --dir ./output`でアトラスとHTMLギャラリーを作成する。

## 変更履歴

- 2026-12-26: 初回登録
