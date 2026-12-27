---
name: "Roblox AI Skills"
genre: "coding-agent"
url: "https://github.com/SyphoDev-yt/roblox-ai-skills"
repo: "SyphoDev-yt/roblox-ai-skills"
license: "unknown"
stars: 532
language: "Python"
created: "2026-10-07"
updated: "2026-12-10"
forks: 76
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 2297
archived: false
flags: ["unverified"]
risk_notes: "READMEはLICENSE.txtを案内し、チャンネル登録者数の節目で無料公開したと説明していますが、ライセンス本文は確認できていません。利用・再配布条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131471581268394168"]
fetched_at: "2026-12-27T15:31:02.844978+00:00"
---

# Roblox AI Skills

## 出来ること

- READMEでは、アイデア選定から制作、公開後の分析までを支援する18個のスキルと7個のagentsを案内しています。制作系には、RojoとKnitのプロジェクトを扱うコード支援、JSON仕様からPNGモックアップ・Rojoモデル・Luau builderを作るUI支援、マップ設計、BlenderでのMeshParts制作、テクスチャ・マテリアル、VFX、音素材の検索と組み込み、R15/R6アニメーション、カットシーンがあります。各機能はREADMEの説明で、独立した動作検証は行われていません。

## 目的・背景

- READMEは、Claude CodeのskillsとagentsでRobloxゲームの企画、制作、公開、分析を進める構成として説明しています。`create-roblox-game`が制作段階をつなぎ、`roblox-build-orchestrator`がアセット制作を複数agentsに割り当てるとしています。

## 依存関係

- README記載の全体要件はClaude Code、公式MCPを有効にしたRoblox Studio、Python 3.11以降です。スキル導入コマンドにはNode.jsが必要です。3DモデルとアニメーションにはBlender 4.xが必要で、生成メッシュの任意ルートを使う場合のみ無料のHugging Faceアカウントが必要とされています。各機能の追加要件はREADMEのRequirements節を参照してください。

## 実行条件

- READMEのQuick startでは、`npx skills add SyphoDev-yt/roblox-ai-skills -g --skill "*" --agent claude-code -y`で導入し、Claude Codeを再起動して`/roblox-skills-setup`を実行する手順を案内しています。インストーラーを使う場合はリポジトリのZIPを取得して展開し、Windowsでは`install.ps1`、macOS/Linuxでは`bash install.sh`を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude CodeとRoblox Studioを用意し、必要な環境を確認する。
2. README記載のnpxコマンドまたはOS別インストーラーでスキルを導入する。
3. Claude Codeを再起動して`/roblox-skills-setup`を実行する。
4. `/roblox-game-ideas`や`/create-roblox-game`などのスキルを使い始める。

## 変更履歴

- 2026-12-27: 初回登録
