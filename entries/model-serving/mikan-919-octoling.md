---
name: "octoling"
genre: "model-serving"
url: "https://github.com/mikan-919/octoling"
repo: "mikan-919/octoling"
stars: 3
forks: 0
open_issues: 0
size_kb: 240
language: "Rust"
created: "2026-11-21"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 55
commits_90d: 55
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/mikan_919_main/status/2125255288274182344"]
fetched_at: "2026-11-25T17:29:12.518523+00:00"
---

# octoling

> 出典の確認日時: 2026-11-25 17:28 UTC ～ 2026-11-25 17:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Inkling-2 Miniの文章部分をNVIDIA GPU 1枚で推論するエンジン。公式safetensors（NVFP4、MXFP8）と、条件に合うStrata SQ-10形式の重みを読み込める。ターミナルからの質問、OpenAI互換HTTP API、ベンチマークの機能がある。README記載の性能比較はRTX 5060 Ti 16 GB・WSL2などの条件での作者測定で、入力文や生成文によって速度が変わる。

## 目的・背景

- Inkling-2 Miniの文章部分を単一のNVIDIA GPUで動かす推論エンジンとして説明されている。生成では公式の下書きモデルを使った投機的デコードに対応する。

## 依存関係

- Rust 1.88以降、CUDAドライバと互換性のあるNVRTCが必要。CPUはx86-64かつAVX-512対応。ビルドにはNix flakeを使う方法と、Rust・NVRTCを用意してCargoでビルドする方法が記載されている。重み・トークナイザー等は別途用意する。

## 実行条件

- README記載の対応条件はNVIDIA計算能力12.0（GeForce RTX 50シリーズ）、Linux。動作確認した環境はWSL2のみ。SQ-10では文脈長8,192トークン・下書きモデル込みで約13 GBのVRAMが目安。公式重みは19.5 GBで、一部expertを主記憶に置く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Nixがある環境では、`git clone https://github.com/mikan-919/octoling`、`cd octoling`、`nix develop -c cargo build --release`でビルドする。READMEのSQ-10手順に従って量子化重みと公式リポジトリのtokenizer・下書きモデルを用意し、`./target/release/octoling chat models/sq10 "質問" low`で質問する。APIは`./target/release/octoling serve models/sq10 127.0.0.1:8080`で起動する。

## 変更履歴

- 2026-12-05: 初回登録
