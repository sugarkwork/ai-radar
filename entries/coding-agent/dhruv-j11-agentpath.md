---
name: "AgentPath"
genre: "coding-agent"
url: "https://github.com/dhruv-j11/agentpath"
flags: ["unverified"]
risk_notes: "早期アルファ版。ライセンスと利用条件は確認できていない。変更の検出だけでは、その変更がバグを隠したかどうかは判定できない。 GitHub APIでライセンスを確認できていません。"
repo: "dhruv-j11/agentpath"
stars: 2
forks: 0
open_issues: 0
size_kb: 1636
language: "TypeScript"
created: "2026-12-26"
updated: "2026-12-29"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rS_alonewolf/status/2137783171542654999"]
fetched_at: "2026-12-29T09:51:19.549669+00:00"
---

# AgentPath

## 出来ること

- Git上のPlaywrightテスト変更を監査し、skipの追加、検証条件の削除・緩和、ネットワーク応答のスタブ化など、テストを通過しやすくする17種類の変更を報告する。READMEによれば、旧テストを新しいビルドで再実行し、旧版が失敗して新版が成功する場合にPRチェックを失敗させる設定もできる。

## 目的・背景

- コーディングエージェントがテストを緩めてCIを通してしまう変更を見つけるためのツール。READMEは、変更の検出だけではバグを隠したかどうかは分からず、旧テストの実行が必要だと説明している。

## 依存関係

- 監査にはGitを使う。旧テストの再実行には対象プロジェクトのPlaywrightを使う。

## 実行条件

- READMEのデモではGitとNode.js 22.13以降または24以降が必要。auditはコミット間を比較するため、変更を先にコミットする。掲載時点のREADMEはバージョン0.1.0-alpha.9を早期アルファと表記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリで変更をコミットし、Playwrightテストのディレクトリに合わせて `npx agentpath audit --base origin/main e2e` を実行する。READMEによれば、この監査はGit上の内容を読み、テストを実行しない。旧テストの再実行には `--rerun` を指定する。

## 変更履歴

- 2026-12-29: 初回登録
