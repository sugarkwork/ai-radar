---
name: "Flexodeal"
genre: "3d-motion"
url: "https://github.com/sfu-nml/flexodeal"
repo: "sfu-nml/flexodeal"
license: "LGPL-2.1"
stars: 11
language: "C++"
created: "2024-11-14"
updated: "2026-11-28"
forks: 3
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 10655
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/thegreatest_sv/status/2135450765812752518"]
fetched_at: "2026-12-23T06:22:25.009780+00:00"
---

# Flexodeal

## 出来ること

- 公式READMEでは、Hill型筋モデルとdeal.II有限要素ライブラリを使い、骨格筋組織の3D動的または準静的変形を計算するライブラリと説明されている。既定の計算領域は簡略化されたヒト内側腓腹筋。READMEは「works out of the box」な完成品ではなくモデリング用フレームワークとして扱い、必要に応じてコードを変更するよう案内している。

## 目的・背景

- READMEによると、基礎となる材料特性と数値アルゴリズムは2024年の骨格筋組織3Dモデル論文に記載されている。READMEには、この枠組みを使用した複数の研究も列挙されている。

## 依存関係

- README記載のビルド依存先はdeal.II。Flexodealの最新版はdeal.II v9.5.1で動作し、v9.6でも問題なく使えた利用者がいるとの記述がある。

## 実行条件

- READMEのインストール案内ではdeal.IIの利用可能環境としてLinuxとmacOSを挙げている。構造化された六面体メッシュが必要で、hanging nodeは現時点で未対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. deal.IIをダウンロードしてコンパイルする。READMEはv9.5.1を最新版との組み合わせとして案内している。
2. Flexodealの最新リリースZIPを取得するか、リポジトリをcloneする。
3. Flexodealのディレクトリで `cmake . -DCMAKE_BUILD_TYPE=Release -DDEAL_II_DIR=<path/to/deal.II>` を実行し、その後 `make` でビルドする。
4. 既定形状・既定の活性化とひずみ条件で実行するには `./flexodeal` を実行する。結果出力先は `-OUTPUT_DIR` で変更できる。
5. 四辺点ごとの一覧ファイルを生成するには `./flexodeal -QP_LIST_ONLY` を実行する。READMEでは `qp_data.backup.qp.csv` が生成されるとしている。

## 変更履歴

- 2026-12-23: 初回登録
