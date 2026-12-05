---
name: "PandaDOS"
genre: "coding-agent"
url: "https://github.com/uniquechao/PandaDOS"
repo: "uniquechao/PandaDOS"
license: "Apache-2.0"
stars: 289
language: "TypeScript"
created: "2026-07-31"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 15
size_kb: 26513
archived: false
flags: ["unverified"]
risk_notes: "特定の導入環境での動作や効果は独立検証していない。運用にはBun、Git、tmux、認証済みClaude CodeまたはCodex CLIが必要。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Ryrenz/status/2119500213496811597"]
fetched_at: "2026-11-22T14:11:31.598186+00:00"
---

# PandaDOS

> 出典の確認日時: 2026-11-22 14:10 UTC ～ 2026-11-22 14:11 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude CodeまたはCodexを実行エージェントとして、Issueに記した成果・受け入れ条件・優先度に沿う作業をキューで進める。計画、実装、検証、引き継ぎを管理し、ブラウザーやスマートフォンから会話、ターミナル、ファイル、Git変更、承認、実行概要を確認できる。中断後の復旧、プロジェクト方針に沿ったコミット・プッシュ、作業結果の要約にも対応するとREADMEは説明する。

## 目的・背景

- Claude CodeやCodex自体を置き換えず、Issueキュー、進捗可視化、承認方針、プロジェクト知識の保持を加え、継続的な監督を減らすためのセルフホスト型コントロールプレーン。

## 依存関係

- コントロールプレーンにはBun、Git、tmux、書き込み可能な `~/.panda/` が必要。各実行環境にはGit、tmux、認証済みClaude CodeまたはCodex CLIが必要。確認・要約などに使うOpenAI互換ドライバーモデルは強く推奨されるが、必須とはされていない。

## 実行条件

- MacまたはLinuxのワークステーションでローカル実行でき、継続運用には常時稼働するホストとSSH経由のローカルまたはリモート実行環境を推奨。READMEの手動手順はリポジトリをcloneし、`bun install --frozen-lockfile`、各種チェックとビルドを行って `bun run start` で起動する。初回起動時に管理者用ワンタイムトークンを `~/.panda/admin-token` に作成する。

対応言語: READMEには英語・簡体字中国語・日本語版へのリンクがある。これはドキュメントの言語であり、エージェントの入力・出力に使える自然言語の対応範囲はREADME抜粋から確認できない。（出典: https://github.com/uniquechao/PandaDOS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 推奨手順は、PandaDOSのGitHub ReleasesからOS・CPUアーキテクチャに合う安定版バンドルと同一リリースの `SHA256SUMS` を取得し、展開前にSHA-256を照合すること。バンドルの `ARTIFACT.md`、`README.md`、`DEPLOY.md` を確認して `./bin/pandados` で起動する。別案として、Claude CodeまたはCodexにREADME掲載のインストール指示文を渡せる。

## 変更履歴

- 2026-12-05: 初回登録
