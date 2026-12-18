---
name: "Compiler Toolchain"
genre: "other"
url: "https://github.com/call-me-sensei-app/compiler-toolchain"
repo: "call-me-sensei-app/compiler-toolchain"
license: "unknown"
stars: 3
language: "Shell"
created: "2026-12-15"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 28
archived: false
flags: ["unverified"]
risk_notes: "投稿者はUE 5.9のNanite・Lumen・MegaLightsをスマートフォンで動作させたと述べているが、添付READMEが説明するのはコンパイラ等のツールチェーンとUE 5.9統合ガイドの案内であり、投稿記載の実機・FPS・メモリ値やスマートフォン上での描画手順は確認できない。これらの性能・対応状況は投稿者の主張で、独立検証済みではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/juminoz/status/2133402067670860251"]
fetched_at: "2026-12-18T00:21:40.377508+00:00"
---

# Compiler Toolchain

## 出来ること

- READMEによると、LLVM/Clang/LLD、SPIRV-Tools、SPIRV-Cross、CPythonのフォークを固定コミットからビルドし、GitHub Actionsで事前ビルド済みアーカイブを作成・配布するツールチェーン。READMEはUE 5.9統合ガイド（Android NDK overlay、Linux toolchain、macOS/iOS ld64.lld、Shader SDK/DDC）を案内している。

## 目的・背景

- READMEでは、開発者PCやCIランナーごとにLLVM/Clang、LLD、SPIR-V関連ツール、CPythonを再ビルドする代わりに、toolchain.jsonに固定したコミットをビルドし、配布物をインストールする構成として説明されている。

## 依存関係

- 添付READMEに記載されたローカルビルド対象はmacOS arm64またはLinux x86_64。Android NDK overlay手順では既存NDK、ANDROID_HOME、ツールチェーンのLLVMディレクトリを指定する。その他の実行時依存関係は添付READMEからは確認できない。

## 実行条件

- README記載のインストール例はBash形式で、GitHub Releaseのバージョンとコンポーネント、インストール先prefixを指定する。例ではv2026.12.1を使用。ローカルビルド例はmacOS arm64またはLinux x86_64向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、リポジトリを取得した状態で `./scripts/install.sh --version v2026.12.1 --components llvm,shaders --prefix "$HOME/.compiler-toolchain"` を実行し、続けて `source ~/.compiler-toolchain/env.sh` を実行する。READMEはインストーラーが公開GitHub Releaseから取得し、SHA-256検証を行うと説明している。実用・再現性は未確認。

## 変更履歴

- 2026-12-18: 初回登録
