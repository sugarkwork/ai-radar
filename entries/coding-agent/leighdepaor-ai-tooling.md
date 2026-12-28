---
name: "ai-tooling"
genre: "coding-agent"
url: "https://github.com/LeighdePaor/ai-tooling"
repo: "LeighdePaor/ai-tooling"
license: "MIT"
stars: 0
language: "PowerShell"
created: "2026-12-03"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5948
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるv1.6.0のskill-install-guard、8条の拒否規則、YAML/JSON等を解析する静的スキャンの変更は、提供されたREADMEでは確認できない。READMEはアーキテクチャ説明を別ファイルに案内しており、ここではリポジトリ作業用のセットアップ・検証手順を確認した。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137459243846688870"]
fetched_at: "2026-12-28T16:06:36.378508+00:00"
---

# ai-tooling

## 出来ること

- Claude Code、Codex互換ツール、Gemini CLI、GitHub Copilot、Cursor、Windsurf向けの指示や設定を共通の場所で管理し、各ツール用のアダプターから参照する構成を提供する。READMEにはセットアップ用スクリプトと、構成・インデックス・アダプター参照などを確認する検証スクリプトが案内されている。

## 目的・背景

- ツールごとに異なる設定ファイルを個別管理すると重複や設定のずれが生じるため、共有リソースを一元化し、複数ツールや開発環境で一貫して使えるようにすることを目的としている。これはREADMEに記載されたプロジェクトの説明。

## 依存関係

- README記載の前提条件はGitリポジトリとPowerShell 7以降（pwsh）。利用するAI開発ツールは任意で、すべてを用意する必要はない。

## 実行条件

- READMEはWindows、macOS、Linuxのx64およびARM64での利用を説明している。セットアップ例は `pwsh ./ai-tooling/scripts/setup-ai-tooling.ps1`。検証例は `pwsh ./ai-tooling/scripts/validate-ai-tooling.ps1` で、終了コード0が検証成功、1が失敗。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitリポジトリ内から `pwsh ./ai-tooling/scripts/setup-ai-tooling.ps1` を実行し、その後 `pwsh ./ai-tooling/scripts/validate-ai-tooling.ps1` を実行する。セットアップ対象を明示する場合は `-Root /path/to/repository` を指定できる。READMEによればセットアップは冪等で、既存ファイルを黙って上書きしない。

## 変更履歴

- 2026-12-28: 初回登録
