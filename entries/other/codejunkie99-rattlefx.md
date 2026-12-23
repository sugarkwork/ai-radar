---
name: "RattleFX"
genre: "other"
url: "https://github.com/codejunkie99/rattlefx"
repo: "codejunkie99/rattlefx"
stars: 1
forks: 2
open_issues: 0
size_kb: 16305
language: "Rust"
created: "2026-12-22"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Av1dlive/status/2135762782104723858"]
fetched_at: "2026-12-23T18:30:27.818303+00:00"
---

# RattleFX

## 出来ること

- READMEでは、モーショングラフィックス、VFX合成、3Dアニメーション向けの制作環境として説明されている。ネイティブデスクトップUI、CLIレンダラー／自動化ツール、ループバックTCP制御サーバー、stdio MCPサーバーを提供すると記載。CLIの例としてプロジェクト作成、ショーケース生成、情報表示、コマンド実行、静止画・動画レンダリング、Lottieのインポート／エクスポートが掲載されている。機能や性能、テスト結果の数値はREADMEの記載であり、独立に確認したものではない。

## 目的・背景

- READMEでは、Pure Rattleコア、Rustエンジン、Rune GPU UIを組み合わせたモーショングラフィックス／VFX合成・3Dアニメーション制作環境として紹介されている。

## 依存関係

- READMEに記載されたビルド要件はRust Edition 2024。デスクトップUIの手順ではRuneリポジトリを`../rune-upstream`にcloneする。その他の依存関係や各機能の追加条件は、ここで確認できたREADME本文の範囲では特定できない。

## 実行条件

- READMEはRust 1.100.0でテストしたと記載している。CLIのビルド例は`cargo build --release --manifest-path rust-engine/Cargo.toml`。デスクトップUIの例はRuneリポジトリをcloneした後、`cargo run --release --manifest-path rune-app/Cargo.toml`を実行する。記載されたテスト・性能数値はプロジェクト側の報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIを使う場合、Rustを用意して`cargo build --release --manifest-path rust-engine/Cargo.toml`を実行する。生成された実行ファイルはREADMEの例では`rust-engine/target/release/rattlefx-cli`。たとえば`rattlefx-cli new project.ecproj --name "Lower Third" --width 1920 --height 1080 --fps 30 --duration 5`でプロジェクトを作り、`rattlefx-cli render project.ecproj --out frame.png --time 1.25`の形式でフレームをレンダリングする。MCPサーバーは同実行ファイルに`mcp`を渡して起動する設定例がREADMEにある。

## 変更履歴

- 2026-12-23: 初回登録
