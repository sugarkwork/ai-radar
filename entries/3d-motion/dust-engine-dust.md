---
name: "Dust"
genre: "3d-motion"
url: "https://github.com/dust-engine/dust"
repo: "dust-engine/dust"
stars: 147
forks: 5
open_issues: 3
size_kb: 12327
language: "Rust"
created: "2021-03-08"
updated: "2026-12-13"
archived: false
license: "MPL-2.0"
commits_30d: 3
commits_90d: 73
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125794171453571252"]
fetched_at: "2026-12-29T23:28:43.300600+00:00"
---

# Dust

## 出来ること

- 公式READMEによると、疎なボクセルシーンをハードウェアレイトレーシングで描画し、MagicaVoxelの`.vox`ファイルを読み込める。HDR出力、トーンマッピング、空の大気表現に対応し、対応するNVIDIA GPUではDLSSアップスケーリングを利用できる。

## 目的・背景

- Rust製の3Dボクセルレンダリングエンジン。READMEでは、物理ベースのレイトレーシングにBevyとVulkanを使用すると説明している。

## 依存関係

- READMEに記載されたビルド要件はRust nightlyとBazelisk。BazelはSlangシェーダーのコンパイルと実行時アセットのバンドルに使われる。

## 実行条件

- `VK_KHR_ray_tracing_pipeline`と`VK_KHR_acceleration_structure`をサポートするGPUとドライバーが必要。対応OSは添付READMEでは明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで`bazelisk build -c opt //...`を実行してビルドし、`bazelisk run -c opt //:dust`でデモを起動する。Cargoでもコードのみのビルドは可能だが、READMEによるとシェーダーのコンパイルと実行時アセットのバンドルには少なくとも一度Bazelを実行する必要がある。

## 変更履歴

- 2026-12-29: 初回登録
