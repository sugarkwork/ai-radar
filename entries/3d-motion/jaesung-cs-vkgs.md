---
name: "vkgs"
genre: "3d-motion"
url: "https://github.com/jaesung-cs/vkgs"
repo: "jaesung-cs/vkgs"
license: "MIT"
stars: 165
language: "C++"
created: "2024-03-17"
updated: "2026-11-07"
forks: 21
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 4751
archived: false
flags: ["unverified"]
risk_notes: "性能値（RTX 4090で350+ FPS、Apple M2 Proで50+ FPS）はREADME記載の作者報告で、独立した実測結果ではない。READMEはプロジェクトを積極的には保守していないと記載。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/dextune/status/2121618908725620880"]
fetched_at: "2026-12-15T18:21:21.128346+00:00"
---

# vkgs

## 出来ること

- 事前学習済みのvanilla 3D Gaussian Splattingモデルを表示するVulkanビューア。可視点のみのソート・描画、深度バッファを使った不透明オブジェクトとの描画をREADMEが説明している。READMEには1600×900でRTX 4090 350+ FPS、Apple M2 Pro 50+ FPSとの作者報告がある。

## 目的・背景

- READMEによると、主な目的はレンダリング速度の最大化。

## 依存関係

- README記載の要件はVulkanSDK 1.3.296.0以上（slangcを含む）とCMake 3.15以上。Git submoduleとしてVulkanMemoryAllocator、glm、glfw、imgui、argparse、vulkan_radix_sortを使用する。

## 実行条件

- デスクトップビューアの入力は事前学習済みのvanilla 3DGSモデル（.ply）。実行にはVulkan SDKとCMakeが必要。READMEではWindows向け実行ファイルの配置例も示している。Python bindingはWIPで、READMEはWindowsまたはLinuxが要件、macOSでは動作しないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git submodule update --init --recursive`でサブモジュールを取得し、`cmake . -B build`、`cmake --build build --config Release -j`でビルドする。`./build/vkgs_viewer -i <ply_filepath>`でPLYモデルを指定して起動する。

## 変更履歴

- 2026-12-15: 初回登録
