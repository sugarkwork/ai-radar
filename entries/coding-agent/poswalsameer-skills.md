---
name: "poswalsameer/skills"
genre: "coding-agent"
url: "https://github.com/poswalsameer/skills"
repo: "poswalsameer/skills"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-09-25"
updated: "2026-11-06"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 53
archived: false
flags: ["unverified"]
risk_notes: "リポジトリにLICENSEが確認できず、ライセンスは不明。writing-testsはreferush_firebase/functions向けの固有ルールを含む。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/samposwal/status/2131318393118806232"]
fetched_at: "2026-12-27T19:22:17Z"
---

# poswalsameer/skills

## 出来ること

- PR差分と関連ファイルを読み、意図、正しさ、契約、失敗時の挙動を確認してマージリスクを評価する手順を提供する。コード最適化用の手順はI/O、アルゴリズム、データ構造、非同期処理、メモリ、インフラコストを点検する。テスト作成用の手順はVitestとFirestore Emulatorを前提に、テスト順序やモック方法を指定する。

## 目的・背景

- 作者は日常業務および自身のreferrush関連作業で使うスキル集と説明している。

## 依存関係

- writing-testsはVitest、Firebase Admin、Firestore Emulatorを前提とし、referush_firebase/functions内のCloud Functionsとヘルパー向けと記載。ほかの2つのSKILL.mdは特定の実行フレームワークや依存パッケージを要件として明記していない。

## 実行条件

- 利用するコーディングエージェント環境はリポジトリ内資料で特定できず不明。writing-testsはFirestore Emulator上での実行を指定する一方、明示的に依頼されない限りテストやnpm等を実行しないよう定めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubリポジトリから目的に応じてpr-review、code-optimization、writing-testsの各SKILL.mdを参照する。pr-reviewはPRの差分と関連ファイルを読み具体的なマージリスクを評価する。code-optimizationは実行経路とI/O等を追って改善点を評価する。writing-testsは対象ソースと内部ヘルパーを読み、指定された順序・モック規則に沿ってテストを作成する。

## 変更履歴

- 2026-12-27: 初回登録
