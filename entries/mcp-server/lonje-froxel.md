---
name: "Froxel"
genre: "mcp-server"
url: "https://github.com/lonje/froxel"
repo: "lonje/froxel"
license: "MIT"
stars: 28
language: "Rust"
created: "2026-10-24"
updated: "2026-12-27"
forks: 2
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 62097
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「MCPサーバーでカエルのデモを作成した」という個別の経緯は、READMEでは確認できない。READMEはWeb版にMCPサーバー、ブリッジ、CLIがないと明記しているため、利用環境による機能差に注意。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131886822653305292"]
fetched_at: "2026-12-27T07:37:59.673239+00:00"
---

# Froxel

## 出来ること

- MagicaVoxel形式の.voxを開いて編集・保存でき、GPUパストレーサーでレンダリングできます。ボーン、ポーズ、アニメーションクリップを扱い、glTF/GLBへ出力できます。Rhaiスクリプトをオブジェクトに持たせてパラメーター用スライダーを表示でき、GodotとBlender向けのブリッジでスライダー操作やメッシュのライブ取り込みができます。エージェント操作用のMCPサーバーも備えます。これらはREADMEの説明で、独立した動作検証はしていません。

## 目的・背景

- ボクセルモデルを編集・レンダリングし、アニメーションやスクリプトを含む制作物を扱うRust製エディターです。READMEには、内蔵モデルライブラリやスプライトシート出力、コマンドラインでのバッチレンダリングも記載されています。

## 依存関係

- READMEではレンダリングにwgpuを使用し、Metal、Vulkan、DX12、WebGPUに対応、CPUへフォールバックすると説明しています。LinuxではVulkanドライバーが必要です。

## 実行条件

- README記載の対応環境はmacOS、Windows、Linux、FreeBSD、Android、iOS、ブラウザーです。Godot連携はGodot 4.3以降、Blender連携はBlender 4.2以降。ブラウザー版はWebAssemblyで、MCPサーバー、ブリッジ、コマンドラインを含みません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リリースページから対応環境向けの配布物を入手して起動します。例としてREADMEにはexamples/frog.voxとtests/fixtures/examples/lily_pad.voxが挙げられています。スクリプト付きモデルやBlenderブリッジの詳細手順はREADMEからリンクされるdocs/bridges.mdなどを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
