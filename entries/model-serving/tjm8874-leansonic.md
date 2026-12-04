---
name: "LeanSonic"
genre: "model-serving"
url: "https://github.com/tjm8874/LeanSonic"
repo: "tjm8874/LeanSonic"
license: "MIT"
stars: 3
language: "Rust"
created: "2026-11-26"
updated: "2026-11-28"
forks: 0
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25724
archived: false
flags: ["unverified"]
risk_notes: "Blackwell上での実性能、Leanによる検証の妥当性、ゲートの実効性はREADMEから独立に確認できない。対象モデルの記述には将来モデル名も含まれる。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/tjm8874/status/2126543429350080743"]
fetched_at: "2026-11-28T16:22:54.188772+00:00"
---

# LeanSonic

## 出来ること

- READMEは、NVIDIA Blackwell（sm_120 / sm_100）向けLLM推論エンジンを掲げ、Lean 4の仕様・コード生成、Rust製チューナー、RustランタイムとBlackwell向けPTX/CUDAカーネルからなる構成を説明している。CLIにはinfo、schedules、verify-parity、tune、プロンプト実行、serveの各機能が記載されている。

## 目的・背景

- READMEの説明では、カーネル最適化におけるハードウェア制約や数値差異と、自律的なコード生成に伴う報酬ハックや未信頼コード実行のリスクに対処するため、Lean 4の形式仕様と複数の自動検査ゲートを組み合わせる設計としている。これらの効果や検査の実効性は独立には確認していない。

## 依存関係

- READMEはRustワークスペースについて「Zero Third-Party Rust Dependencies」と記載している。Lean 4、Lake、CUDA関連ツールやGPUなど、Rust以外のビルド・実行依存関係の完全な要件は提示されたREADME抜粋からは確認できない。

## 実行条件

- READMEに記載された対象ハードウェアはNVIDIA Blackwell（sm_120 / sm_100）。Rustワークスペースのビルド例としてcargoコマンド、Leanのコード生成・証明確認例としてlakeコマンドが示されている。実機での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、リポジトリをcloneしてディレクトリへ移動し、`cargo run --release -p leansonic-cli -- info`を実行する。プロンプト実行例は`cargo run --release -p leansonic-cli -- -p "Explain Looped Transformers on Blackwell" --max-tokens 16`。

## 変更履歴

- 2026-12-04: 初回登録
