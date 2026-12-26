---
name: "Forge"
genre: "other"
url: "https://github.com/0xtlt/forge"
repo: "0xtlt/forge"
license: "Apache-2.0"
stars: 725
language: "Rust"
created: "2026-11-14"
updated: "2026-12-26"
forks: 57
open_issues: 57
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 27110
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのリポジトリライセンス表示はApache-2.0だが、READMEのライセンスバッジはMIT / Apache-2.0としている。 GitHub APIのライセンス表示はApache-2.0だが、READMEのバッジはMIT / Apache-2.0としている。適用されるライセンス条件はリポジトリ内のLICENSEを含めて確認が必要。投稿にあるビルド時間の比較は、提供されたREADME本文では確認できないため掲載しない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136735373946699776"]
fetched_at: "2026-12-26T18:33:38.967826+00:00"
---

# Forge

## 出来ること

- READMEによると、Forgeはrustc向けのコード生成バックエンドで、独自のバックエンドを使ってLLVMの代わりにコードをコンパイルする。CargoをラップするCLIも提供し、Cargoのマニフェスト、ロックファイル、ワークスペースをそのまま使い、コンパイル済みクレートをコンテンツアドレス方式のストアで共有すると説明している。

## 目的・背景

- READMEはForgeを「Drop-in Rust compiler & build cache. Zero LLVM.」と説明し、Cargoの代わりにforgeコマンドを使う設計を掲げている。

## 依存関係

- READMEのソースビルド手順ではRust nightly-2026-11-13とrustc-dev、rust-src、llvm-toolsコンポーネントを指定している。導入スクリプトはrustupでRust 1.101.0をインストールすると記載。

## 実行条件

- READMEではmacOS Apple Silicon、Linux glibcのx86-64およびarm64向けの事前ビルドを案内。WindowsはWSL2でLinux版を使う方法と、実験的なネイティブx64 MSVC/GNUの方法を記載している。ネイティブWindowsではFORGE_EXPERIMENTAL_WINDOWS=1が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `curl --proto '=https' --tlsv1.2 -fsSL https://raw.githubusercontent.com/0xtlt/forge/main/install.sh | sh`。導入後はREADMEにある例に従い `forge doctor` でインストール状態を確認できる。

## 変更履歴

- 2026-12-26: 初回登録
