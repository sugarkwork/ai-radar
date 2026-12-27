---
name: "GreedyTile"
genre: "other"
url: "https://github.com/GeEom/greedytile"
repo: "GeEom/greedytile"
license: "MIT"
stars: 28
language: "Rust"
created: "2025-07-06"
updated: "2026-12-07"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 10
size_kb: 1827
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124820253297267114"]
fetched_at: "2026-12-27T11:20:43.043631+00:00"
---

# GreedyTile

## 出来ること

- 入力画像から3×3ピクセルタイルを抽出して新しいパターンを生成する。タイルの配置では有効な選択肢が少ない位置を優先し、元画像のピクセル比率やピクセル間の距離パターンを考慮する。選択肢がなくなった場合は局所領域のピクセルを取り除いて続行する。回転、反転、配置アニメーションの生成に対応する。

## 目的・背景

- 元画像の局所的なタイル制約を保ちながらパターンを合成するツール。READMEでは制約に基づく高速なパターン合成として説明されている。

## 依存関係

- READMEには依存関係の一覧は記載されていない。

## 実行条件

- READMEの手順ではRust 1.88.0以降を使い、`cargo install greedytile`でインストールする。コマンドラインツールとライブラリのインターフェースがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust 1.88.0以降の環境で`cargo install greedytile`を実行し、`greedytile input.png`で画像からパターンを生成する。ディレクトリ内の画像を回転・反転・アニメーション付きで処理する例は`greedytile ./patterns/ -r -m -v`。

## 変更履歴

- 2026-12-27: 初回登録
