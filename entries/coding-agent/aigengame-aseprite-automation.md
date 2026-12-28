---
name: "SPA — Aseprite Automation for AI Agents"
genre: "coding-agent"
url: "https://github.com/aigengame/aseprite-automation"
repo: "aigengame/aseprite-automation"
license: "MIT"
stars: 35
forks: 4
open_issues: 7
size_kb: 30519
language: "Python"
created: "2026-09-10"
updated: "2026-12-22"
archived: false
commits_30d: 3
commits_90d: 100
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130935557228319195"]
fetched_at: "2026-12-28T03:43:51.202872+00:00"
---

# SPA — Aseprite Automation for AI Agents

## 出来ること

- AsepriteをCLI、Agent Skill、MCPサーバー経由で操作し、レイヤー、フレーム、セル、タグ、スライス、パレット、タイルセット、タイルマップを作成・編集できる。フレーム時間やセル位置の調整、PNG・GIF・PNG連番・JSONメタデータ付きスプライトシート等の書き出しにも対応。対応する編集をプランにまとめ、確認してから一度の保存で実行できる。

## 目的・背景

- AIエージェントのワークフローからAsepriteを利用し、編集可能なネイティブ形式の素材を維持しながら、ゲーム用画像等を作成・検証・書き出しするためのツール。READMEでは、画質の目視確認やゲームへの組み込みは利用者の作業としている。

## 依存関係

- Python 3.13以上、uv、別途インストールしたAsepriteが必要。MCP利用時はMCP用のoptional extraをインストールする。Agent Skillの導入にはNode/npmが必要。

## 実行条件

- Aseprite実行ファイルのパスをSPA_ASEPRITE_EXECUTABLEに設定して spa info で確認する。Asepriteは同梱されず、対応操作はAsepriteのバッチモードで実行する。README記載の導入例はPyPIからuvでインストールする方法と、開発版をGitHubから取得してインストールする方法。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Python 3.13で `uv tool install --python 3.13 aseprite-automation` を実行し、Aseprite実行ファイルを `SPA_ASEPRITE_EXECUTABLE` に設定して `spa info` で確認する。続いて `spa sprite create` で `.aseprite` を作成し、`spa paint ellipse` で描画、`spa export image` でPNGを書き出し、`spa sprite validate` で保存済みファイルの寸法等を検査する。各コマンドは既定でJSONを返す。

## 変更履歴

- 2026-12-28: 初回登録
