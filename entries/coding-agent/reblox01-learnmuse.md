---
name: "LearnMuse"
genre: "coding-agent"
url: "https://github.com/reblox01/LearnMuse"
repo: "reblox01/LearnMuse"
license: "MIT"
stars: 44
language: "Python"
created: "2026-11-09"
updated: "2026-12-17"
forks: 11
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 61
size_kb: 1635
archived: false
flags: ["unverified"]
risk_notes: "機能や効果の説明と例はREADMEの作者による記述であり、独立した実運用・再現性の確認は未実施。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2135726486615441908"]
fetched_at: "2026-12-24T16:04:49.885785+00:00"
---

# LearnMuse

## 出来ること

- Muse.ai上で、完了セッションの振り返りから再利用可能なSkill案を作り、提案をステージングして別の検証役で確認する学習ループを追加する。既存Skillの更新を優先し、Skill案は利用者の承認後に適用する設計。メモリとSkillの用途を分け、利用状況を台帳に記録し、週次のCuratorで古いSkillを削除せずアーカイブする。これらはREADMEに記載された機能・設計で、実動作の独立確認はしていない。

## 目的・背景

- READMEによると、Hermes Agentのセッション後レビュー、Skillシステム、Curatorの考え方を参考にしつつ、Muse.ai向けにSkillとplaybookとして一から構成したもの。Skillの文章は独自に書いたと作者が説明している。

## 依存関係

- READMEは「No Docker, no LLM key, no separate engine. Muse is the engine.」と説明している。Muse.aiの利用が前提。追加のAPI購入が不要という投稿の主張はREADMEの「no LLM key」と整合するが、アカウント条件やMuse.ai側の利用条件・料金はこの資料から確認できない。

## 実行条件

- READMEの最短手順は、Muse.aiにGitHub上のSkill packをインストールするよう依頼する方法。ターミナルからはリポジトリをcloneし、`./scripts/install.sh`を実行する例が記載されている。台帳の初期化例は`python3 tools/ledger.py init --db /tmp/learnmuse-test.db`。OSやMuse.aiのプラン条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Muse.aiにREADME記載のインストール指示を送り、直近セッションのlearning reviewを依頼する。提案をすべてステージし、個別に検証し、変更ごとの承認なしにインストールしないよう指示する。続けて毎日のレビューを設定し、提案数を最大5件に制限する例がある。ターミナル利用時はclone後に`./scripts/install.sh`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
