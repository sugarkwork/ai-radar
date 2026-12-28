---
name: "Apricus Engine"
genre: "other"
url: "https://github.com/hey-arofia/apricus-engine"
repo: "hey-arofia/apricus-engine"
license: "MPL-2.0"
stars: 2
language: "Rust"
created: "2026-12-25"
updated: "2026-12-28"
forks: 0
open_issues: 4
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 350
archived: false
flags: ["unverified"]
risk_notes: "投稿はv0.3.0と説明するが、添付READMEはv0.4.0。READMEによるとレイアウト系はテストされている一方、描画系へ未接続であり、日常的なウェブ閲覧には使えない段階。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137495689278144548"]
fetched_at: "2026-12-28T15:16:08.443351+00:00"
---

# Apricus Engine

## 出来ること

- READMEによると、Arena-backed DOM、WHATWG HTML5 tokenizerとtree builder、CSS tokenizer/parser・selector matching・cascade・computed styles、layout tree構築とボックスモデル計算を備える。Rayonによる並列 declaration matching と computed-style resolution、Cairoソフトウェア描画、SDL2プレビューシェルも記載されている。描画は現状ハードコードされた表示リストを使い、レイアウトとは接続されていない。

## 目的・背景

- READMEは、RustとC++20で書かれた実験的ブラウザーエンジンと説明する。DOMやHTML/CSS処理、レイアウトを実装・検証しつつ、レンダリング接続は未完了としている。

## 依存関係

- READMEに記載された構成要素はRust workspace、C++20、CMake、cxx、Cairo、libpng、SDL2、Rayon。詳細なプラットフォーム別導入条件はCONTRIBUTING.mdを参照するよう案内されているが、その資料は今回の入力に含まれない。

## 実行条件

- READMEのビルド例はCMakeとNinjaを使い、続けてcargo check/testとctestを実行する。具体的なOS別セットアップ、依存パッケージ導入、CLI利用条件はCONTRIBUTING.mdに委ねられており、今回の資料からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のビルド・検証手順：
```sh
cmake -S . -B build -G Ninja
cmake --build build
cargo check --workspace --all-targets
cargo test --workspace
ctest --test-dir build --output-on-failure
```

## 変更履歴

- 2026-12-28: 初回登録
