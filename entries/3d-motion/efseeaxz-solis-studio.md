---
name: "Solis Studio"
genre: "3d-motion"
url: "https://github.com/EFSEEaXZ/solis-studio"
repo: "EFSEEaXZ/solis-studio"
license: "AGPL-3.0"
stars: 19
language: "Rust"
created: "2026-12-07"
updated: "2026-12-17"
forks: 1
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 5801
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿抜粋はライブMCPツール57件と述べるが、README冒頭のバッジは112件、本文はオフライン3件＋ライブ109件と記載。比較表にもライブ57件とあるため、数値が不一致。 README内でMCPツール数が112（オフライン3＋ライブ109）と、比較表・元投稿で57ライブと異なる。対象バージョンやツール数の差の理由はREADMEだけでは確定できない。READMEの性能比較は記載されたGTX 1660 Ti・Windows・特定シーンと設定の範囲に限られ、独立測定ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132173710832341286"]
fetched_at: "2026-12-26T22:57:13.454265+00:00"
---

# Solis Studio

## 出来ること

- READMEによると、単一のRust実行ファイルにGPUパストレーサーと3D制作機能を備え、モデリング、スカルプト、ヘアグルーミング、リギング、アニメーション、ワールド生成、PBRマップのベイク、ゲーム向け.glb出力に対応する。Principled BSDFの一部、HDRI、ノーマル/AO/曲率ベイク、Smart PBR素材、地形生成、IKなども記載されている。MCPブリッジで開いているシーンをエージェントから編集でき、エージェント編集はStudioのUndo履歴を共有すると説明。README内のMCPツール数は112（オフライン3＋ライブ109）と、比較表の57ライブで不一致がある。

## 目的・背景

- レンダリング、ゲームアセットおよびワールド制作を、人とエージェントが同じインタラクティブなエディター上で行う3Dスタジオとして紹介されている。READMEはCyclesとの限定条件付きベンチマークも掲載するが、独立検証済みの結果ではない。

## 依存関係

- READMEのビルド手順はstable Rust toolchainを必要とすると記載。GPU描画はwgpu経由でVulkan、DX12またはMetalを利用すると説明されている。HDRI取得用スクリプトとしてPython 3を呼び出す例がある。

## 実行条件

- 配布済みアーカイブはWindows x64とLinux x64向けとREADMEに記載。GPUが必要で、wgpu経由のVulkan、DX12またはMetalに対応すると記載されている。ソースビルド例は`cargo build --release`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startではReleasesからWindows x64またはLinux x64のアーカイブを取得するか、stable Rust toolchainで`cargo build --release`を実行する。起動例は`solis`。HDRIを取得する例として`py -3 tools/fetch_hdri.py`も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
