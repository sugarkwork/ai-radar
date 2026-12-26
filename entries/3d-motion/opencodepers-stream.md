---
name: "Stream"
genre: "3d-motion"
url: "https://github.com/opencodepers/Stream"
repo: "opencodepers/Stream"
license: "MIT"
stars: 25
language: "Rust"
created: "2026-12-05"
updated: "2026-12-26"
forks: 2
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31652
archived: false
flags: ["unverified"]
risk_notes: "READMEはHoudiniとの機能名の共通性を説明していますが、StreamはHoudiniではなく、README記載の未実装機能・制限があります。READMEの実機動作主張は独立検証していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136507271135846677"]
fetched_at: "2026-12-26T04:24:37.415239+00:00"
---

# Stream

## 出来ること

- READMEによると、SOPノードで形状生成・加工、地形生成と侵食、布・SPH流体シミュレーション、Voronoi破砕と剛体処理を行えます。VOPのビジュアルデータフローノードはVEXへコンパイルされ、LOPではUSDステージにプリミティブ、ライト、カメラ、マテリアル、バリアントを記述してUSDAへ出力します。README記載の制限には、布の自己衝突、流体の泡、ピース同士のメッシュ衝突、バイナリUSD、任意のVEXコード、Houdini Engine、プラグインSDK等の非対応があります。

## 目的・背景

- READMEでは、Houdiniと同じ名前のネットワーク、ノード、パラメーターを採用したジオメトリ制作向けデスクトップアプリと説明されています。同READMEは「It is not Houdini」と明記しています。

## 依存関係

- READMEに明記されたビルド依存関係はRust edition 2024です。

## 実行条件

- READMEはWindows、Linux、macOS対応を掲げています。Rust edition 2024で `cargo build --release` を実行し、生成された `target/release/stream` を起動する手順を掲載しています。GUI実行のほか、シーンJSONの指定や、CLIでのcook・OBJ/USDA出力例も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust edition 2024の環境でリポジトリをビルドします。

```sh
cargo build --release
./target/release/stream
```

README記載のシーン起動例は `./target/release/stream scene.json` です。

## 変更履歴

- 2026-12-26: 初回登録
