---
name: "memU"
genre: "agent-framework"
url: "https://github.com/NevaMind-AI/memU"
repo: "NevaMind-AI/memU"
license: "unknown"
stars: 14689
language: "Python"
created: "2025-07-29"
updated: "2026-12-26"
forks: 1116
open_issues: 194
commits_30d: 42
commit_cadence: "daily"
commits_90d: 91
size_kb: 110503
archived: false
flags: ["unverified"]
risk_notes: "READMEはQuick startで「Free · Unlimited」と案内していますが、利用条件や上限の詳細は記載箇所から確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2124424646389018730"]
fetched_at: "2026-12-26T23:16:03.895025+00:00"
---

# memU

## 出来ること

- 複数セッション・エージェント・デバイスで共有するLLM wiki型の記憶システムとして説明されています。エージェントの履歴から再利用可能なMarkdownスキルを抽出し、後続の類似タスクで検索して利用する流れも記載されています。対応エージェントやOSごとの記録・検索状況はREADMEの表を参照してください。

## 目的・背景

- セッションをまたいでエージェントの記憶を共有し、過去の履歴から有用な知識やワークフローを再利用することを目的としています。これらはREADMEに記載された設計・機能の説明であり、独立した性能評価ではありません。

## 依存関係

- READMEのQuick startではmemUのAPIキー取得とエージェントへのセットアップ指示を案内しています。Self-hosted構成では独自のストレージとembedding providerが必要とされています。具体的なプロバイダーや全依存関係はこのREADME記載範囲では特定できません。

## 実行条件

- READMEのバッジにはPython 3.11+とあります。READMEが示す対応状況はOS・ホストエージェント・モードごとに異なります。LinuxではCodexのVS Code extensionは検索のみ、Claude Code CLIとOpenClawは記録・検索対応と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、memu.soからAPIキーを取得し、エージェントにmemu.pro/SKILL.mdを読み込んでセットアップするよう指示する手順が案内されています。Self-hostedでは、リポジトリ内のSKILL.mdをエージェントに読み込ませる手順が記載されています。

## 変更履歴

- 2026-12-26: 初回登録
