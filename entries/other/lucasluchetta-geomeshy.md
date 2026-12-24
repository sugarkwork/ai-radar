---
name: "GeoMeshy"
genre: "other"
url: "https://github.com/LucasLuchetta/GeoMeshy"
repo: "LucasLuchetta/GeoMeshy"
stars: 265
forks: 33
open_issues: 0
size_kb: 24990
language: "Rust"
created: "2026-12-06"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135757894159380667"]
fetched_at: "2026-12-24T04:16:23.909469+00:00"
---

# GeoMeshy

## 出来ること

- `.geo`宣言または`.rhai`スクリプトから形状を生成し、GLB・OBJ・STL、PNGプレビュー、JSON検査結果、HTML閲覧用ファイルを出力する。READMEは固定seedで同じメッシュと測定値を生成できると説明している。これらはREADMEの記述であり、独立した動作確認ではない。

## 目的・背景

- 3Dモデルを読みやすいコードとして作成し、ゲーム向けアセットに変換する用途を掲げる。READMEはスタイライズされたモデルの例を掲載し、写真のような写実的な高精細彫刻を代替するとは述べていない。

## 依存関係

- Rust stableをインストールしてリポジトリのルートから実行する手順がREADMEにある。個別の外部依存関係一覧は確認できていない。

## 実行条件

- CPUで実行可能とREADMEに記載。Rust stableを用い、例として`cargo run --locked -p geomeshy-cli --bin geomeshy -- build examples/game_assets/supply_airship.rhai`を実行する。出力先は既定でモデルの親ディレクトリ内の`out`。`--out DIR`で変更できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Rust stableを用意する。2. リポジトリルートで`cargo run --locked -p geomeshy-cli --bin geomeshy -- build examples/game_assets/supply_airship.rhai`を実行する。3. 出力されたプレビューとJSON検査結果を確認し、形状を調整する。READMEは、サイズ検査の合格だけでは見た目の品質を保証しないと記載している。

## 変更履歴

- 2026-12-24: 初回登録
