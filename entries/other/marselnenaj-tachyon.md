---
name: "Tachyon"
genre: "other"
url: "https://github.com/marselnenaj/tachyon"
repo: "marselnenaj/tachyon"
license: "MIT"
stars: 273
language: "Rust"
created: "2026-12-09"
updated: "2026-12-10"
forks: 19
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 6597
archived: false
flags: ["unverified"]
risk_notes: "性能・精度の優位性と低メモリでの動作はREADME上の作者報告。独立した再現・検証は未確認。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/0xMarsel/status/2130647747149660193"]
fetched_at: "2026-12-10T08:20:25.154345+00:00"
---

# Tachyon

## 出来ること

- READMEでは、OpenStreetMapの地名・住所検索エンジンとして、タイプ中の住所・番地・道路・都市・POI検索、曖昧な入力や略記への対応、逆ジオコーディング、構造化住所検索を説明している。Photon互換のHTTP APIを提供し、国別の読み取り専用インデックスファイルを使用する。日本語の住所例として「丸の内1-9-1」「東京タ」が掲載されている。性能や精度に関する数値は作者のREADME記載。

## 目的・背景

- READMEは、汎用検索エンジンのインデックス構造や長文検索向け処理を避け、ジオコーディング専用のファイル形式と検索エンジンを設計したと説明している。作者はPhotonとの比較でディスク使用量、スループット、精度が改善したと報告し、測定方法はdocs/benchmark.mdにあるとしている。これらの比較結果は独立確認されていない。

## 依存関係

- READMEによると、実行時は単一のRustバイナリと国別の.idxデータファイルを使用し、JVM、OpenSearch、別データベースは不要。ソースからのビルドにはRust 1.75以上が必要。データはGraphHopperの週次Photon exportまたは.raw .osm.pbf extractから構築できる。

## 実行条件

- README記載の事前ビルドバイナリ対象はlinux-x86_64、linux-aarch64、macos-arm64。Dockerイメージはlinux/amd64とlinux/arm64向け。READMEは惑星全体のデータがディスク上で9.57 GiBとし、性能測定で8 GB RAMおよび2 GB RAM制限下の数値を作者報告として記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは日本語の住所・入力接頭辞の検索例を示すが、日本語全般への対応範囲や条件は明記していない。（出典: https://github.com/marselnenaj/tachyon）

## 最短手順

- READMEの例（オーストリアのGraphHopper Photon dumpを使う場合）:
```sh
cargo install --git https://github.com/marselnenaj/tachyon
curl -LO https://download1.graphhopper.com/public/europe/austria/photon-dump-austria-1.0-latest.jsonl.zst
zstd -dc photon-dump-austria-1.0-latest.jsonl.zst | tachyon build --dump - --out shards
tachyon query --data shards --at 16.37,48.21 Mariahilfer Str 120
tachyon serve --data shards --listen 127.0.0.1:8789
```

## 変更履歴

- 2026-12-10: 初回登録
