---
name: "VROOOM"
genre: "other"
url: "https://github.com/google/vrooom"
repo: "google/vrooom"
license: "Apache-2.0"
stars: 322
language: "Rust"
created: "2026-12-12"
updated: "2026-12-24"
forks: 24
open_issues: 0
commits_30d: 44
commit_cadence: "daily"
commits_90d: 44
size_kb: 6969
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応範囲はプロジェクトの説明に基づく。独立した動作確認や性能比較は未確認で、投稿文もゲーム性能比較は未公開としている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Pirat_Nation/status/2136024113009320332"]
fetched_at: "2026-12-24T16:13:36.847511+00:00"
---

# VROOOM

## 出来ること

- READMEは、VROOOMをRust製の64-bitソフトウェアVulkan 1.4 Installable Client Driver (ICD) と説明している。Craneliftによるシェーダー・サンプラーのJIT、マルチコアのコマンド処理、最大8Kのレンダーターゲット、Geometry Shaders、Transform Feedback、ray query・acceleration structure関連機能を挙げている。これらはREADMEに記載された機能説明であり、独立した実測結果ではない。

## 目的・背景

- CPU上でVulkanのグラフィックス・コンピュート処理を行うソフトウェアドライバーの実装。READMEはLinuxデスクトップ向けWSIとAndroid Vulkan HALの構成も説明している。

## 依存関係

- Linux向けREADMEのビルド前提としてRust toolchain（cargo、rustc）、clang、wayland-scanner、wayland-protocols、libwayland-dev、libxcb1-dev、libxcb-shm0-devが列挙されている。E2Eテスト・検査にはlibvulkan-dev、vulkan-tools、glslang-toolsが必要とされる。

## 実行条件

- READMEのQuick StartはLinuxホストを対象とし、リリースビルド、ICDマニフェスト生成、vulkaninfoによる確認、ローカルC E2Eテストの手順を掲載している。Androidはdocs/ANDROID.mdを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではREADME記載の前提ツールを用意し、`cargo build --workspace --release`でビルドする。続いてREADMEの例に従って`vrooom_icd.json.in`からICDマニフェストを生成し、`VK_DRIVER_FILES`を指定して`vulkaninfo --summary`を実行する。これはREADMEの手順の要約であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-24: 初回登録
