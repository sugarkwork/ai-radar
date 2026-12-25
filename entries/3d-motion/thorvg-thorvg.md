---
name: "ThorVG"
genre: "3d-motion"
url: "https://github.com/thorvg/thorvg"
flags: ["unverified"]
risk_notes: "ジャンルはモーション関連として分類。対象は2Dベクター描画エンジン。添付READMEの範囲ではビルドコマンドや必須外部依存の一覧は確認できない。"
repo: "thorvg/thorvg"
stars: 1974
forks: 277
open_issues: 188
size_kb: 413056
language: "C++"
created: "2020-08-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 86
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:14:47.798129+00:00"
---

# ThorVG

## 出来ること

- SVG、Lottie、GIFの描画やアニメーション再生を扱う。図形、グラデーション、文字、マスク、合成、ぼかしなどにも対応するとREADMEは説明している。

## 目的・背景

- アプリや制作ツールにベクター描画を組み込むためのC++ライブラリ。CPUラスタライズと、必要な機能を選んで構成できる設計を採用している。

## 依存関係

- C++ベース。READMEではモジュールを選択してビルドできると説明している。必須の外部ライブラリやバージョンの一覧は添付範囲では不明。

## 実行条件

- READMEはWindows、macOS、Linux、Android、iOS、Web、Tizen、RTOS系環境を挙げている。ディスプレイサーバーを使わない描画にも対応するとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 描画先のコンテキストをThorVGに渡し、APIで描画ノードを操作して、レンダーバックエンドで同期または非同期に描画する。具体的なAPI呼び出し例やビルド手順は添付範囲にない。

## 変更履歴

- 2026-12-25: 初回登録
