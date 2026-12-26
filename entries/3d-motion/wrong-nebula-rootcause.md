---
name: "Rootcause"
genre: "3d-motion"
url: "https://github.com/wrong-nebula/rootcause"
repo: "wrong-nebula/rootcause"
license: "MIT"
stars: 28
language: "Rust"
created: "2026-12-09"
updated: "2026-12-10"
forks: 5
open_issues: 1
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 11430
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132732389377868126"]
fetched_at: "2026-12-26T10:34:21.359287+00:00"
---

# Rootcause

## 出来ること

- 木、地形、水、岩、空、雲、バイオームなどのプロシージャル生成を行い、CLI・MCP・宣言的なRootcause-Pipeから操作する。READMEでは`.glb`、heightfield、impostor、instanceファイルなどを出力でき、Three.js、Godot 4、Unity、Unreal Engine 5、Blenderを出力先として挙げている。エンジン間の出力一致、生成時間、種数などの性能値はREADMEの作者側の記載で、独立測定は未確認。

## 目的・背景

- AIエージェントが自然環境やワールドを生成し、ゲームエンジン向けに出力するためのheadlessなRust製エンジンとして説明されている。READMEはCLI、MCP、WASMからの利用を掲げる。

## 依存関係

- READMEのQuickstartではRustのCargoによるCLIビルドとNode.jsによるWASMパリティ確認コマンドが示されている。実行時の全依存関係や各出力形式の利用条件はREADME記載範囲から確定できない。

## 実行条件

- README記載の基本手順は`cargo build --release -p rootcause-cli`でCLIをビルドし、`./target/release/rootcause eval`にRootcause-Pipe式と出力指定を渡す方法。WASMは`./scripts/build_wasm.sh`でビルドする手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`cargo build --release -p rootcause-cli`でCLIをビルドする。生成式を`rootcause eval -e '...' --out glb,lookdev6_png,terrain_bundle,world_bundle,manifest --out-dir ./out`のように渡して出力する。式の例では`seed(42)`、`target("unreal5")`などを指定している。

## 変更履歴

- 2026-12-26: 初回登録
