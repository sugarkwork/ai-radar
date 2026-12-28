---
name: "Jolteon"
genre: "other"
url: "https://github.com/wrong-nebula/jolteon"
repo: "wrong-nebula/jolteon"
license: "MIT"
stars: 332
language: "Rust"
created: "2026-12-04"
updated: "2026-12-25"
forks: 38
open_issues: 24
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 18546
archived: false
flags: ["unverified"]
risk_notes: "投稿文にあるOBJ・STL・USDAの読み込み対応と、framing・clipping・occlusion・exposure・numerical validity・convergenceの各チェックは、添付READMEで確認できません。READMEで確認できる形式はglTF/GLB、.blend、.hdr、PNG、OpenEXRです。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130852502937493943"]
fetched_at: "2026-12-28T06:26:09.455224+00:00"
---

# Jolteon

## 出来ること

- READMEによると、JolteonはRust製のヘッドレス3Dレンダラーで、realtime、fast、ptの3エンジンを備えます。宣言的なJolteon-Pipe、CLI、WASM、MCPサーバーを提供し、MetalとVulkanのGPUバックエンドは任意です。READMEの例では、glTF/GLB、Blenderの.blendシーン、Radiance .hdrの入力、PNGとOpenEXRの出力を扱っています。

## 目的・背景

- READMEは、ヘッドレス環境でAIエージェントが使える小型のレンダラーとして説明し、単体利用のほか、他のツールが生成した形状やアニメーションをレンダリングする構成を挙げています。サイズや速度に関する比較値も掲載されていますが、この下書きではREADME掲載の測定値として扱い、独立検証済みとはしません。

## 依存関係

- READMEはCPU版をpure Rust、外部Rust crate依存なし（stdのみ）と説明しています。GPU機能は任意で、Vulkanでは対応ドライバーと互換デバイスが必要です。OIDN 3の機能では外部から重みファイルを配置または指定する手順が記載されています。

## 実行条件

- README記載のビルド手順は、CPU版がmacOS/Linux/Windows、Metal GPU版がmacOS、Vulkan GPU版がWindows/Linuxです。Rustのcargoでreleaseビルドします。VulkanはVulkan 1.2と必要な拡張を備えた互換デバイスを要求します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得して `cargo build --release --bin jolteon --bin jolteon-mcp` を実行します。GPU版をビルドする場合は `cargo build --release --features gpu --bin jolteon` を使います。実行例は `jolteon render asset.blend --mode pt --spp 16 --out asset.png` です。

## 変更履歴

- 2026-12-28: 初回登録
