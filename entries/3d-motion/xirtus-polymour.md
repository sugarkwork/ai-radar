---
name: "Polymour"
genre: "3d-motion"
url: "https://github.com/xirtus/polymour"
repo: "xirtus/polymour"
license: "GPL-3.0"
stars: 23
language: "Rust"
created: "2026-11-16"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 10632
archived: false
flags: ["unverified"]
risk_notes: "READMEにある機能・性能の説明は作者側の記述であり、独立した動作確認や性能測定は未確認。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/andreasxirtus/status/2134448336769863990"]
fetched_at: "2026-12-20T19:11:11.700632+00:00"
---

# Polymour

## 出来ること

- 公式READMEは、3Dモデリング、2D CADスケッチと押し出し・回転、リトポロジー、UV展開、PBRレイヤー塗装、プロシージャルVFX、破砕、GPUパストレーシングを機能として挙げている。また、ネイティブMCPサーバーの機能として、シーン操作、プレビュー描画、メッシュ検査、エクスポートなどのツールを列挙している。これらはREADME上の説明であり、独立した実測結果ではない。

## 目的・背景

- READMEでは、PolymourをRust製の3Dスイートとして紹介し、BlenderのワークフローとHoudiniのプロシージャル機能などをまとめることを掲げている。これは作者側の位置づけの説明。

## 依存関係

- READMEのMCP設定例は、`polymour-mcp`コマンドを起動する構成を示している。READMEはGPU描画についてwgpuのMetal、Vulkan、DX12バックエンドにも言及している。詳細な依存関係や各環境での要件は、確認できたREADME記載だけでは特定できない。

## 実行条件

- READMEはリリースページからのビルド済みバイナリ取得と、RustワークスペースをCargoでビルド・実行する方法を案内している。GPU描画の例では`gpu-wgpu` featureを指定している。必要なOS、GPU要件、Rustのバージョンは確認できた記載からは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアントの設定に次のサーバー項目を追加し、`polymour-mcp`を起動コマンドとして指定する。READMEではClaude Desktop、Cursor、Antigravityへの接続例として示されている。

```json
{
  "mcpServers": {
    "polymour": {
      "command": "polymour-mcp",
      "args": []
    }
  }
}
```

実行環境での接続・動作は未確認。

## 変更履歴

- 2026-12-20: 初回登録
