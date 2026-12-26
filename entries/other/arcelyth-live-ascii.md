---
name: "Live-ASCII"
genre: "other"
url: "https://github.com/Arcelyth/live-ascii"
repo: "Arcelyth/live-ascii"
license: "MIT"
stars: 250
language: "Rust"
created: "2026-03-25"
updated: "2026-10-21"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 11598
archived: false
flags: ["unverified"]
risk_notes: "顔追跡の動作や各機能の実用性は独立検証していない。README記載の必要SDKはLive2D Cubism SDK Core 5-r.5。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132264555950858747"]
fetched_at: "2026-12-26T21:29:18.957350+00:00"
---

# Live-ASCII

## 出来ること

- Live2D Cubismモデルを端末上に描画し、顔追跡にも対応するとREADMEに記載。矢印キーでカメラを移動し、`+`／`-`キーでズームする。

## 目的・背景

- Live2D Cubismモデルをターミナルで表示するためのRustプロジェクト。READMEには、将来の作業としてLive2Dフレームワークのcrate分離、プロセス操作、複数表情の同時利用が挙げられている。

## 依存関係

- Live2D Cubism SDK Core 5-r.5が必要。顔追跡を使う場合はOpenSeeFaceを起動し、既定のUDPポート11573へデータを送る。

## 実行条件

- プロジェクトルートに`.env`を作成し、`CubismSDKDir`にSDKの`Core/lib`ディレクトリのパスを設定する。RustのCargoで実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Live2D Cubism SDK Core 5-r.5を用意し、`.env`に`CubismSDKDir=/path/to/your/CubismSDK/Core/lib`を設定する。
2. モデルを指定して`cargo run --release -- ./path/to/model.model3.json`を実行する。
3. 顔追跡を使う場合はOpenSeeFaceを起動してから`cargo run --release -- ./path/to/model.model3.json --camera`を実行する。
4. 操作キーやアクションを設定する場合、モデルと同じフォルダに`model_name.live.json`を置く。

## 変更履歴

- 2026-12-26: 初回登録
