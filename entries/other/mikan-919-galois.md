---
name: "Project Galois (galois-rs)"
genre: "other"
url: "https://github.com/mikan-919/galois"
repo: "mikan-919/galois"
license: "unknown"
stars: 15
language: "Rust"
created: "2026-12-06"
updated: "2026-12-25"
forks: 2
open_issues: 0
commits_30d: 91
commit_cadence: "daily"
commits_90d: 91
size_kb: 10362
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能値・検証結果は作者側の報告で、独立した実測として確認していない。提示されたREADME抜粋では、具体的なOS・GPU/CUDA以外の実行条件や各サブモジュールの依存関係を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mikan_919_main/status/2131278384613511593"]
fetched_at: "2026-12-27T20:23:48.418427+00:00"
---

# Project Galois (galois-rs)

## 出来ること

- READMEによると、Rustと独自CUDA C++による研究開発エンジンで、定数メモリ状態の言語モデル設計を扱う。MES-KVのほか、MES-MoE、ICENet、RC-Muonなど複数の研究実装・サブモジュールを掲載し、論文や一部の成果物へのリンクを案内している。

## 目的・背景

- READMEは、外部crateに依存しないRust実装と独自CUDAカーネルを使う統合エンジンとして説明している。投稿文のMES-KV紹介は、このリポジトリ内の一研究テーマに対応する。性能・精度に関する記載はREADME上の作者報告であり、独立検証済みの結果ではない。

## 依存関係

- READMEの説明ではRust標準ライブラリ（std）とnvcc FFIを使用し、CUDA C++カーネルを含む。各モジュールの追加依存関係は提示されたREADME抜粋から確認できない。

## 実行条件

- README記載のベンチマーク環境はNVIDIA GeForce RTX 5060 Ti（16 GB VRAM）、CUDA 13.5。ビルド例としてNix開発環境とcargoのcuda,tools featureを示す。対応OSや必要なRust・nvccの版は提示された抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示されたビルド例：`nix develop -c env GALOIS_SKIP_NEXT=1 cargo build --release --features cuda,tools`。実行例は抜粋が途中で切れているため、コマンド全体や実行方法は確認できない。

## 変更履歴

- 2026-12-27: 初回登録
