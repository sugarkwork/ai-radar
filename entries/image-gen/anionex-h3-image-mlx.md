---
name: "H3 Image MLX"
genre: "image-gen"
url: "https://github.com/Anionex/h3-image-mlx"
repo: "Anionex/h3-image-mlx"
stars: 104
forks: 11
open_issues: 4
size_kb: 26773
language: "Python"
created: "2026-11-10"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 21
commits_90d: 50
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ai_hakase_/status/2121410802678698426"]
fetched_at: "2026-12-13T00:26:29.118895+00:00"
---

# H3 Image MLX

## 出来ること

- 公式READMEは、Apple Silicon Mac上でMiniMax H3 Imageを使ったローカルのテキスト画像生成と複数画像編集に対応し、CLIとPython APIから利用できると説明している。W8A8量子化、Metalによる高速化、段階実行、重みのオンデマンド読み込み、先読みと非同期処理によるメモリ使用量や待ち時間の削減も説明されている。README記載のベンチマーク値は作者側の測定結果であり、独立した実測としては扱わない。

## 目的・背景

- Apple Silicon上でH3 Imageをローカル実行し、量子化と段階的な重み読み込みなどで推論時のメモリ使用量を抑えることを目的とする。READMEでは特定の構成・測定条件での速度とメモリ使用量の比較を掲載している。

## 依存関係

- 提示されたREADME抜粋では、具体的な依存パッケージ一覧を確認できない。

## 実行条件

- 公式READMEに記載された条件は、Python 3.11以降、Metal対応のMac。新規にモデルを用意する場合のディスク容量として49.30 GBを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME抜粋では、インストールや初回生成のコマンド部分を確認できないため、具体的な手順は記載しない。

## 変更履歴

- 2026-12-13: 初回登録
