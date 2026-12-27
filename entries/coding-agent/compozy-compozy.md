---
name: "CompozyOS"
genre: "coding-agent"
url: "https://github.com/compozy/compozy"
repo: "compozy/compozy"
license: "MIT"
stars: 2960
language: "Go"
created: "2026-03-28"
updated: "2026-12-27"
forks: 207
open_issues: 59
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 532181
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131980096458379622"]
fetched_at: "2026-12-27T03:54:46.395163+00:00"
---

# CompozyOS

## 出来ること

- Claude Code、Codex、CursorなどのエージェントCLIを、端末を閉じても継続するセッションとして起動・管理する。セッションごとのGit worktree、ツール呼び出しの人間承認、エージェントCLI間の引き継ぎ、サブエージェントへの委任、スケジュールやイベントを使う自動化を備える。常駐エージェントはスケジュールに沿ってプロジェクトを確認し、報告や判断が必要な提案をセッションに残す。これらはREADMEの機能説明であり、独立した実機検証ではない。

## 目的・背景

- 複数のエージェントCLIを並行利用すると、端末やセッションの管理、承認待ちの把握、定期実行の組み立てが煩雑になるという課題に対し、既存CLIのセッションをまとめて見渡し、操作するための制御面を提供する。

## 依存関係

- READMEはClaude Code、Codex、OpenCodeを常駐エージェントのチェックインに必要なエージェントとして挙げる。モデル利用は各自のサブスクリプションまたはAPIキーを使い、CompozyOSはモデルアクセスを再販売しないと説明している。詳細な依存関係はREADMEの該当記載だけでは確定できない。

## 実行条件

- READMEによるとCLIはmacOS、Linux、Windows（x64）で動作する。インストールは公式インストーラー、Homebrew、npmの方法が記載されている。サインインは任意で、Compozy Cloud機能を使う場合はアカウントログインが必要。ローカル作業はログイン後オフラインでも実行できると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`compozy install`でプロバイダーを選び、必要なら`compozy account login`でサインインした後、作業対象リポジトリで`compozy session new --agent general --name first-run`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
