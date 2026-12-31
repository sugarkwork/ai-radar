---
name: "Reify"
genre: "coding-agent"
url: "https://github.com/reify-engine/reify"
repo: "reify-engine/reify"
license: "Apache-2.0"
stars: 2
language: "C++"
created: "2026-12-29"
updated: "2026-12-31"
forks: 2
open_issues: 3
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 10797
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はReify v0.1.0とするが、添付READMEが説明しているのはv0.3.0。投稿中の版固有の性能・実演主張をREADMEで照合できない。 元投稿はv0.1.0について述べている一方、添付READMEはv0.3.0を説明している。READMEは途中で切れているため、残りの依存関係・実行条件・最短手順は確認できない。README中の性能値や動作結果は作者側の記載であり、独立実測ではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138462650862285234"]
fetched_at: "2026-12-31T07:37:25.107601+00:00"
---

# Reify

## 出来ること

- READMEによると、ReifyはAIコーディングエージェントがC ABI v3と29個のCLIコマンドを介してゲームを操作するC++23エンジン。`reify why-invisible`などで可視性・音声・入力の原因を照会し、`fork-patch`、`explore`、`diff`等を使う設計が説明されている。LinuxではVulkan、macOS Apple SiliconではMetalを利用するとREADMEにある。

## 目的・背景

- READMEは、従来のゲームエンジンのGUIを人間の操作向けに設計されたものと位置づけ、エージェントがスクリーンショットから状態を推測する代わりに、ゲーム状態や物理的因果を直接照会できるエンジンを目指すと説明している。人間は完成したゲームを開き、最終的な見た目や操作感を判断するという設計思想も記載されている。

## 依存関係

- README冒頭で確認できる範囲ではC++23、CMake、LinuxのVulkanまたはmacOS Apple SiliconのMetalに言及がある。完全な依存関係一覧は添付READMEの範囲外で確認できない。

## 実行条件

- README冒頭ではLinux（Vulkan）およびmacOS Apple Silicon（Metal）を記載。Windows DX12やモバイル向けRHIは未構築のバックエンドとしてREADMEが挙げている。ビルド手順や必要なツールの全条件は添付READMEの範囲外で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの表示言語として日本語版READMEへのリンクがある。ゲーム内容やエージェント入出力機能の日本語対応範囲は、この記載だけでは確認できない。（出典: https://github.com/reify-engine/reify）

## 最短手順

- READMEにある診断例：`reify why-invisible --game "$GAME" --target entity:513 --tier T3 --tick 122 --assets ./scene.json`。READMEは、対象エンティティの可視ピクセル数や遮蔽原因を返す例を掲載している。実際の導入・ビルド手順は添付READMEの範囲外で確認できない。

## 変更履歴

- 2026-12-31: 初回登録
