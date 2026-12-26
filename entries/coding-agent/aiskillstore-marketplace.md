---
name: "Skill Store Marketplace Repository"
genre: "coding-agent"
url: "https://github.com/aiskillstore/marketplace"
repo: "aiskillstore/marketplace"
license: "unknown"
stars: 518
language: "Python"
created: "2025-12-20"
updated: "2026-12-26"
forks: 56
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1390754
archived: false
flags: ["unverified"]
risk_notes: "監査結果は報告用で、リスク判定だけでは承認済みスキルの公開を自動停止しないとREADMEに記載。個々のスキルには個別のライセンスが適用されるため、利用前に各スキルのLICENSEを確認する必要がある。投稿文は「監査済みスキルはすべて審査を通過」と述べるが、READMEでは自動スキャンに加えてメンテナーの審査があると説明している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2124150087454507045"]
fetched_at: "2026-12-26T14:05:16.940047+00:00"
---

# Skill Store Marketplace Repository

## 出来ること

- 承認済みAgent Skill、対応する記録、自動セキュリティ監査結果を公開するカタログリポジトリ。READMEはClaude CodeとCodex向けのCLI導入を案内しており、導入コマンドは `npx skillstore add author/skill-name`。例として `npx skillstore add aiskillstore/code-review` を掲載している。

## 目的・背景

- Skill Storeプラットフォームのコンテンツリポジトリ。Skillの投稿はGitHubのプルリクエストではなくプラットフォームから行い、自動セキュリティ分析後にメンテナーが審査・承認するとREADMEに記載されている。監査は危険コード、プロジェクト範囲外のファイルアクセス、外部ホストへの通信、難読化コード、認証情報の扱いなどを検査対象とする。

## 依存関係

- README記載のCLI実行例は `npx` を使用する。追加の依存関係はREADMEに記載なし。

## 実行条件

- READMEはClaude CodeとCodexを対応ツールとして挙げている。インストール後、Claude Codeは自動検出し、Codexではセッション再起動が必要と説明されている。OSやNode.jsのバージョン要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ターミナルで `npx skillstore add author/skill-name` を実行する。READMEの例は `npx skillstore add aiskillstore/code-review`。Codexで使う場合はインストール後にセッションを再起動する。

## 変更履歴

- 2026-12-26: 初回登録
