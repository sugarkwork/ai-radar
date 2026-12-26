---
name: "CPUI"
genre: "other"
url: "https://github.com/DEEIX-AI/cpui"
repo: "DEEIX-AI/cpui"
license: "Apache-2.0"
stars: 2915
language: "Rust"
created: "2026-11-28"
updated: "2026-12-26"
forks: 176
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5374
archived: false
flags: ["unverified"]
risk_notes: "README記載のメモリ使用量、実行ファイルサイズ、描画速度はプロジェクト側の説明であり、独立した実測値としては確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2132302931429134372"]
fetched_at: "2026-12-26T20:40:09.327821+00:00"
---

# CPUI

## 出来ること

- Rustのデスクトップアプリ向けUIフレームワーク。CPUで描画し、GPUやブラウザー／スクリプトランタイムを必要としないとREADMEに記載されています。40種類以上のウィジェットを含みます。

## 目的・背景

- READMEでは、ネイティブアプリとして機械語にコンパイルし、OSのウィンドウ、入力メソッド、クリップボード、ファイルダイアログ、アクセシビリティの各インターフェースを利用する設計と説明されています。

## 依存関係

- RustプロジェクトとしてCargoを使用します。READMEのクイックスタート例では依存クレートとしてcpui 0.4.3を指定しています。

## 実行条件

- READMEのバッジにはRust 1.89以上とあります。対応状況はmacOS 13以上、Windows 10以上、Linuxはglibc 2.28以上がVerified、iOS 16以上とAndroid 8（API 26）以上はExperimentalと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargo.tomlの[dependencies]に`cpui = "0.4.3"`を追加し、READMEの例のように`App`を実装して`cpui::run(Options::default(), アプリ状態)`を呼び出します。READMEはアニメーションを含むDebugビルドについて、依存パッケージの最適化設定`[profile.dev.package."*"] opt-level = 2`も掲載しています。

## 変更履歴

- 2026-12-26: 初回登録
