---
name: "SkillKit"
genre: "coding-agent"
url: "https://github.com/rohitg00/skillkit"
repo: "rohitg00/skillkit"
license: "Apache-2.0"
stars: 1605
language: "TypeScript"
created: "2026-01-20"
updated: "2026-06-02"
forks: 153
open_issues: 53
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 188524
archived: false
flags: ["unverified"]
risk_notes: "READMEでは対応エージェント数や機能を説明しているが、実用性・再現性は独立確認していない。投稿の「31ソース」「46エージェント」はREADMEの記載と一致する。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2125245941385253170"]
fetched_at: "2026-12-28T03:44:10.191389+00:00"
---

# SkillKit

## 出来ること

- AIエージェント用スキルを複数のソースから追加し、エージェント設定先へ同期できる。スキル形式の変換、スタックに応じた候補提示、スキル検索・記憶機能などもREADMEに記載されている。READMEは46エージェントと31ソースを掲げている。

## 目的・背景

- READMEによると、エージェントごとにスキルの形式や配置先が異なるため、同じスキルを個別に書き直したり設定したりする手間を減らすことを目的としている。

## 依存関係

- README記載のインストール方法はnpm、pnpm、bun。Node.jsの必要バージョンなど、詳細な実行依存条件は提示されたREADME抜粋から確認できない。

## 実行条件

- READMEの例では、npm等でインストールするか `npx skillkit` を使い、端末からCLIコマンドを実行する。追加機能のTUI、REST server、peer mesh、agent messagingはoptional packageとして記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例：`npx skillkit init` でエージェント検出と設定ディレクトリ作成、`skillkit add anthropics/skills` でスキル追加、`skillkit sync` でエージェント設定へ反映する。エージェント間の形式変換は `skillkit translate my-skill --to cursor` のように実行する。

## 変更履歴

- 2026-12-28: 初回登録
