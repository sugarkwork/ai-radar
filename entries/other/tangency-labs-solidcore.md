---
name: "solidcore"
genre: "other"
url: "https://github.com/tangency-labs/solidcore"
repo: "tangency-labs/solidcore"
license: "Apache-2.0"
stars: 620
language: "Rust"
created: "2026-10-12"
updated: "2027-01-01"
forks: 183
open_issues: 436
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 413084
archived: false
flags: ["unverified"]
risk_notes: "READMEではAPIはexperimental（0.0.x）で、統合は進行中とされている。最初の利用先はSolidCraftで、Blender連携は確認できない。README記載の機能・目標は独立した実機検証ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138670101897556434"]
fetched_at: "2027-01-01T03:54:24.432177+00:00"
---

# solidcore

## 出来ること

- Rust製のB-repソリッドモデリングカーネル。READMEの対象範囲にはNURBSの数学・曲線と曲面の幾何、B-repトポロジー、交差判定、ブーリアン、フィレット、面取り、オフセット／シェル、スイープ、スキン、プリミティブ、形状修復、質量特性とクエリが含まれる。APIは実験段階（0.0.x）。

## 目的・背景

- NVIDIA SMLibを基に始まり、独自の構成手法も実装するカーネル。READMEは安全なRust、決定的な結果、グローバル状態なし、wasm32ビルド、正確または認証可能な幾何を目標として挙げる。最初の利用先はSolidCraft。

## 依存関係

- READMEのビルド手順はstable Rust toolchainを要求し、rust-toolchain.tomlでrustfmt、clippy、wasm32-unknown-unknownターゲットも導入すると説明している。コンパイルキャッシュ共有用のsccacheは任意。

## 実行条件

- README記載のコマンドはCargoを使う。wasm32-unknown-unknownではスタックが線形メモリ上にあり、既定の約1 MiBではなく、利用側の.cargo/config.tomlで8 MiBなど大きなスタックを指定する例が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本ビルド手順は `cargo build -p solidcore`。READMEにはテスト、整形チェック、clippy、wasmターゲットのチェックも記載されている。

## 変更履歴

- 2027-01-01: 初回登録
