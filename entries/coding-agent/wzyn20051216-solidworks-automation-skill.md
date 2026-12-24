---
name: "SolidWorks Automation Skill"
genre: "coding-agent"
url: "https://github.com/wzyn20051216/solidworks-automation-skill"
repo: "wzyn20051216/solidworks-automation-skill"
license: "MIT"
stars: 3540
language: "Python"
created: "2026-03-17"
updated: "2026-12-20"
forks: 301
open_issues: 11
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 100
size_kb: 11957
archived: false
flags: ["unverified"]
risk_notes: "README記載の評価値はFake Handler/Reviewerと故障注入を使った決定的ベンチマークで、実ユーザーの成功率や本番SLAではない。SolidWorksの実機検証はメンテナーの環境に限られ、他の環境・バージョンでの動作は確認されていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133985143836528779"]
fetched_at: "2026-12-24T06:27:06.137096+00:00"
---

# SolidWorks Automation Skill

## 出来ること

- Codex、Claude、CursorなどのAgentから、SkillまたはMCP経由でSolidWorksなどのCADを自然言語で操作するためのツールキット。実行の追跡、結果の検証、失敗時の復旧判断を備える。READMEでは、Skill、MCP、CAD Studioの3つの利用経路を説明している。

## 目的・背景

- CADの操作をAgentにつなぎ、ツール呼び出しの成功だけでタスク完了とせず、成果物と証拠を検証する設計。READMEは、評価として決定的なエンジニアリングベンチマークを挙げ、実ユーザーの成功率や本番SLAとは区別している。

## 依存関係

- README記載の前提はPython 3.10以上、Node.js 20以上、Git。SolidWorksのネイティブ形式操作にはWindows 10/11 x64と、ローカルにインストールされライセンスされたSolidWorksが必要。AutoCADはDWG/DXF用の任意要件。オープン形式機能の一部ではOCCT用依存パッケージを追加する。

## 実行条件

- WindowsでのSolidWorks COM操作が主な実行条件。READMEによると、非Windows環境はSolidWorks COMを利用できず、オープン形式機能に限り明示的なオプションで利用可能。実機検証はメンテナーのWindows 11とSolidWorks 2026 SP01.1環境に限定される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skill経由の場合、READMEの例は `npx github:wzyn20051216/solidworks-automation-skill --target claude`。MCP経由の場合はリポジトリをcloneし、仮想環境を作成して `requirements.txt` と `mcp-server/requirements.txt` をインストール後、`mcp-server/register_all_ai_mcp.js` を実行する。CAD StudioはGitHub ReleasesからWindows用インストーラーを取得する。いずれか1つの入口を選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
