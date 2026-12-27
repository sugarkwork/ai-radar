---
name: "Roblox DevKit AI"
genre: "coding-agent"
url: "https://github.com/PROROBLOX43/roblox-devkit-ai"
repo: "PROROBLOX43/roblox-devkit-ai"
license: "MIT"
stars: 56
language: "Python"
created: "2026-12-03"
updated: "2026-12-10"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 6956
archived: false
flags: ["unverified"]
risk_notes: "READMEによると0.2.0の初期版。ファイル上で動く機能はテスト済みとの記載がある一方、Roblox Studio MCPとBlender MCPの連携は実機で未確認。記載された機能・効果はREADME上の説明であり、独立検証ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131222447248548031"]
fetched_at: "2026-12-27T21:39:46.287093+00:00"
---

# Roblox DevKit AI

## 出来ること

- READMEでは、Claude Code向けに20 skills、15 agents、Luau安全性チェックhook、15 toolsのローカルMCPサーバー、GitHub Actionをまとめたプラグインと説明。Robloxプロジェクトの解析・検証、Luau lint/typecheck、RemoteやDataStore等のセキュリティ監査、性能レポート、リリース判定を行うとされる。Blenderで作った素材の書き出し検証や予算チェック、実際に編集可能なScreenGuiの制作も扱う。

## 目的・背景

- READMEは、Robloxゲームの機能開発を発見・計画・実装・テスト・レビュー・文書化の流れで扱い、サーバー側の権限管理や安全性、UI、3D素材、リリース確認をまとめて支援する目的を掲げる。個々の機能説明はプロジェクト作者による記載。

## 依存関係

- Quick startにClaude Codeとuvが必要と記載。StudioとBlenderの連携には、それぞれRoblox Studio MCPサーバーとBlender MCP add-onを併用する構成がREADMEに示されている。

## 実行条件

- READMEのQuick startでは、Claude Codeとuvを用意し、Claude Codeでゲームのフォルダーを開いてプラグインを導入する。導入コマンドはREADME記載の `claude plugin marketplace add PROROBLOX43/roblox-devkit-ai` と `claude plugin install roblox-devkit-ai@roblox-devkit`。Studio/Blender MCP連携の実機動作はREADME上で未確認とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、Claude Codeとuvを用意して2つの導入コマンドを実行し、ゲームのフォルダーでClaude Codeを開く。例として `devkit_doctor` による環境確認や、ゲームの監査依頼が挙げられている。Blender素材の流れは、参照・ブロックアウト・モデリング後、Roblox用設定でFBXを書き出し、`asset_export_validate` と `asset_budget_check` で確認してStudioのImport 3Dへ進む手順がREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
