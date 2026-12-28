---
name: "idol-mlx"
genre: "3d-motion"
url: "https://github.com/cfahlgren1/idol-mlx"
repo: "cfahlgren1/idol-mlx"
license: "Apache-2.0"
stars: 17
forks: 2
open_issues: 0
size_kb: 9936
language: "Python"
created: "2026-11-25"
updated: "2026-11-25"
archived: false
commits_30d: 0
commits_90d: 16
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130875155102498841"]
fetched_at: "2026-12-28T05:41:21.896096+00:00"
---

# idol-mlx

## 出来ること

- 画像1枚から3D Gaussian splatを生成し、標準的なPLYまたはGLBで保存できる。フォルダ内の画像をまとめて処理する機能、ブラウザ表示、ターンテーブルGIF/MP4生成、Python APIもREADMEに記載されている。

## 目的・背景

- READMEによると、Idol TurboをApple Silicon上でMLX経由で動かし、通常のIdolより少ないステップで生成するためのツール。README記載のM3 Max測定ではTurboの既定5ステップが16秒、元モデルの50ステップ＋guidanceが191秒。これらはリポジトリ作者の報告で、独立実測ではない。

## 依存関係

- README記載の通常利用条件はuvとmlx-serve。初回にmlx-serveをHomebrew経由で導入し、モデルとTurbo packをダウンロードする。ターンテーブル生成にはGoogle Chrome、Chromium、Brave、Edgeのいずれかが必要。MP4出力にはffmpegが必要。重みのローカル構築には`idol-mlx[merge]`の`mlx`が必要とされる。

## 実行条件

- Apple Silicon搭載Mac、macOS 26.2以降。READMEはIntel Mac、Linux、Windowsには未対応と記載。モデル関連データの初回ダウンロードは約3.2 GBと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uvx idol-mlx photo.jpg`でPLYを生成。`uvx idol-mlx photo.jpg --view`なら生成後にブラウザで表示する。README記載の別例は`idol-mlx photo.jpg --format glb`。

## 変更履歴

- 2026-12-28: 初回登録
