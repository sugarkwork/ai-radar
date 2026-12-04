---
name: "Forma"
genre: "3d-motion"
url: "https://github.com/wrong-nebula/forma"
flags: ["unverified"]
risk_notes: "速度・品質・トークン削減などのベンチマーク値はREADMEの記載で、測定資料や結果の独立確認はできていません。STEP出力は解析曲面を含まず、平面ポリゴン面のソリッドと説明されています。"
repo: "wrong-nebula/forma"
stars: 1282
forks: 94
open_issues: 21
size_kb: 5842
language: "Rust"
created: "2026-12-02"
updated: "2026-12-03"
archived: false
license: "GPL-3.0"
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/s21walker/status/2128250689319244235"]
fetched_at: "2026-12-03T03:37:19.641410+00:00"
---

# Forma

## 出来ること

- READMEによると、Forma-Pipeでプリミティブや加工を宣言的に組み合わせ、メッシュのブーリアン演算、ベベル、シェル化、メッシュ簡略化、空間クエリを行えます。GLB、OBJ、STLなどの読み込み・書き出し、PNGの4方向プレビュー、SVGの技術図面出力に対応するとされています。CLI、WASM/npm、MCPサーバーの利用例があります。

## 目的・背景

- READMEでは、AIエージェント向けに、ヘッドレスBlenderのメッシュモデリングやプレビュー作業を小さなRust製エンジンで扱うことを目的として説明しています。

## 依存関係

- READMEはnpm版を「zero-dependency WebAssembly engine」と説明しています。`.blend`出力には任意のBlenderブリッジを使うと記載されています。

## 実行条件

- README記載の方法では、npm版は`npx -y forma-3d`または`npm install forma-3d`で利用できます。ネイティブ版はRustプロジェクトを取得し、`cargo build --release`でビルドします。MCPサーバーは`npx -y -p forma-3d forma-3d-mcp`で起動する例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのnpm例に従い、Forma-Pipeスクリプトを標準入力から`npx -y forma-3d eval --strict --out flange.glb --render flange.png --draw flange.svg`へ渡すと、GLB、PNG、SVGの出力を指定できます。

## 変更履歴

- 2026-12-04: 初回登録
