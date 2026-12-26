---
name: "Skills Manager"
genre: "coding-agent"
url: "https://github.com/yibie/skills-manager"
repo: "yibie/skills-manager"
license: "MIT"
stars: 481
language: "Swift"
created: "2026-04-05"
updated: "2026-12-23"
forks: 46
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 47
size_kb: 72815
archived: false
flags: ["unverified"]
risk_notes: "READMEではskills.sh検索にオフラインキャッシュを使うと説明されているため、検索全体がオフラインで利用できるとは確認できない。LLMサンドボックスの利用にはClaude、OpenAI、OpenRouter、Ollama、LM Studioのいずれかを使うとされるが、各プロバイダーの接続条件や料金はREADMEからは分からない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132929940412842021"]
fetched_at: "2026-12-26T07:38:16.132708+00:00"
---

# Skills Manager

## 出来ること

- ローカルのスキルライブラリをCollectionsに整理し、Claude Code、Codex、Cursor、Gemini CLIなどのエージェントや個別プロジェクトで利用するためのmacOSアプリ。READMEには、skills.shの検索、8言語の要約表示、LLMサンドボックスでの試用、インストール、エージェント別の読み込み方法が記載されている。

## 目的・背景

- コーディングエージェントごとに異なるスキルの保存場所や読み込み方を、一つのローカルライブラリと管理画面で扱うことを目的としている。

## 依存関係

- macOSアプリはSwiftUI、Swift 6、SwiftDataを使用するとREADMEに記載。サンドボックス試用先としてClaude、OpenAI、OpenRouter、Ollama、LM Studioが挙げられている。各接続先の利用条件はREADMEだけでは確認できない。

## 実行条件

- 配布版はmacOS 14 Sonoma以降、Universal（arm64およびx86_64）。ソースからのビルド手順としてXcodeプロジェクトを開く方法が記載されている。TUIは別途Node.js/npmのビルド手順がREADMEにあるが、必要なバージョンは記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の配布版をダウンロードし、「Skills Manager.app」をApplicationsへ移動する。ソースからビルドする場合は、公式リポジトリをcloneし、SkillsManager.xcodeprojを開く。

## 変更履歴

- 2026-12-26: 初回登録
