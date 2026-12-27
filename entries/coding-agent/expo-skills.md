---
name: "Expo Skills"
genre: "coding-agent"
url: "https://github.com/expo/skills"
repo: "expo/skills"
license: "MIT"
stars: 4472
language: "Python"
created: "2025-11-30"
updated: "2026-12-18"
forks: 306
open_issues: 105
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 49
size_kb: 4742
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2124963950039093260"]
fetched_at: "2026-12-27T16:36:51.053058+00:00"
---

# Expo Skills

## 出来ること

- Expo SDK・React Nativeの開発、デプロイ、アップグレード、デバッグについて、AIエージェントがタスクに応じたスキルを選び、Expo APIやワークフロー、iOS・Android上の制約を参照できます。READMEによると、Expo MCP Serverは最新ドキュメントの参照、互換性のある依存関係のインストール、EASビルドやワークフローの実行・監視、TestFlightのクラッシュデータ取得、シミュレーターのスクリーンショット取得を提供します。

## 目的・背景

- Expoチームが公開するAIエージェント向けのExpo知識集です。READMEは、Expoドキュメント、Expo CLI、EAS CLIを情報の正本とし、スキルはエージェントがそれらを適切に適用するための手引きだと説明しています。スキルをフレームワーク向けのオープンソース群と、有料EASサービスを主目的とする群に分け、サービス向けスキルでは費用とプラン上限を冒頭に示すとしています。

## 依存関係

- スキルCLI経由の導入例は `npx skills@latest add expo/skills --skill '*'` です。Claude CodeとCodexでは、それぞれ公式プラグインマーケットプレイスから導入する方法がREADMEに記載されています。Expo MCP Serverは別途セットアップガイドがあり、expoプラグインにはMCP設定が含まれると説明されています。

## 実行条件

- READMEでは、スキルCLIのコマンドをプロジェクトルートで実行し、導入後にエージェントのセッションを再起動または更新してSKILL.mdを認識させるよう案内しています。スキルCLIの導入先としてCursor、OpenCode、GitHub Copilot、Windsurf、Gemini、Clineなどを挙げ、Claude CodeとCodexにはプラグイン導入を案内しています。詳細なOS要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルCLIを使う場合は、プロジェクトルートで `npx skills@latest add expo/skills --skill '*'` を実行します。特定のエージェントを対象にする場合は `--agent <agent>` を追加し、導入先を選ぶプロンプトに従います。その後、エージェントのセッションを再起動または更新します。更新時は `npx skills@latest update` を実行できます。

## 変更履歴

- 2026-12-27: 初回登録
