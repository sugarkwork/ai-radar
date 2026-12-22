---
name: "JoltCAD"
genre: "3d-motion"
url: "https://github.com/iveezor/JoltCAD"
repo: "iveezor/JoltCAD"
license: "unknown"
stars: 10
language: "Rust"
created: "2026-12-12"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 55
commit_cadence: "daily"
commits_90d: 55
size_kb: 73738
archived: false
flags: ["unverified"]
risk_notes: "READMEはJoltCAD 1.1.0 test branchについて、対応する手動CIの成果物を取得するかソースからビルドするよう案内している。安定版は以前のバージョンの場合がある。投稿およびREADMEの機能説明は独立した動作検証ではない。ライセンス欄はGitHub APIでunknown。READMEには個人・商用利用可との記載がある一方、同梱コードとアートワークはproprietaryとされ、具体的な利用条件はLICENSE本文で要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135072815090934108"]
fetched_at: "2026-12-21T20:19:00.346628+00:00"
---

# JoltCAD

## 出来ること

- 公式READMEは、Rustエンジンが短いコマンドからローカルでモデルを作成し、シーンをメモリ上に保持すると説明している。ライブビューアーで編集を確認するか、MCPとコマンドライン経由で操作できる。READMEはAIにシルエットの確認、関節の動きのテスト、アニメーションのブレンドを依頼できるとも案内している。投稿にあるUV・マテリアルマップ・リギングの個別仕様は、今回提供されたREADME抜粋では確認できない。

## 目的・背景

- READMEは、AIエージェント向けのヘッドレス3D CADとして紹介し、短いコマンドでモデルを作成・編集するワークフローを説明している。投稿者は「AI agentsでローカルに3Dゲームアートを作る」と紹介しているが、これは投稿者の説明であり、独立した性能評価ではない。

## 依存関係

- README抜粋では、AIクライアントとの連携手段としてMCPとコマンドラインが示されている。具体的な依存パッケージや必要なAIクライアントの条件は、この抜粋では確認できない。

## 実行条件

- READMEはWindows Intel/AMD 64-bit、macOS Apple silicon/Intel、Linux x86-64向けのデスクトップ成果物を列挙している。1.1.0 test branchは対応する手動CI実行の成果物またはソースビルドを使うよう案内しており、最新安定版は以前のバージョンの場合がある。Windows版は未署名、macOS版はad hoc署名でApple notarizationなしと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`{"code":"start cylinder cap .3 .18 32;bevel cap .025 4","preview":"quick"}`。コマンドラインでサンプルをレンダリングする例は `./joltcad render examples/workshop.forge Entrance.png entrance`。Windows PowerShellでは `./joltcad` の代わりに `.\joltcad-cli.exe` を使うと案内されている。

## 変更履歴

- 2026-12-22: 初回登録
