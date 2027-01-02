---
name: "Toilet-Pi"
genre: "coding-agent"
url: "https://github.com/mrexodia/toilet-pi"
repo: "mrexodia/toilet-pi"
license: "unknown"
stars: 46
language: "JavaScript"
created: "2026-02-21"
updated: "2027-01-01"
forks: 4
open_issues: 8
commits_30d: 32
commit_cadence: "daily"
commits_90d: 69
size_kb: 3291
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できない。対応OSの明記も確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130195885929669104"]
fetched_at: "2027-01-02T05:39:16.841736+00:00"
---

# Toilet-Pi

## 出来ること

- Pi、OMP、OpenCode、Claude Code、Antigravity（agy）、Optchatのセッションを、モバイル対応Web UIまたはCLIから複数マシンにまたがって監視・操作できる。READMEには、プロンプト送信、権限確認への応答、モデルや思考レベルの切り替え、実行中断、バックグラウンドでのセッション再開、新規セッション開始が挙げられている。Piではライブセッションの表示やローカルTUIとの引き継ぎにも対応すると説明されている。

## 目的・背景

- 複数マシン上のコーディングエージェントを一つの画面やCLIから扱うためのツール。READMEによると各マシンは中央サーバーへ外向きに接続し、開発マシンへの受信ポートは不要で、セッションファイルとモデル認証情報は各マシンに保持される。

## 依存関係

- README記載の要件はNode.js 22.19以降、Git、および対応するコーディングエージェントのいずれか（pi、OMP、OpenCode V2、Claude Code、またはagyなどのACPエージェント）。

## 実行条件

- READMEの基本手順は、リポジトリをcloneしてnpm run setupを実行し、npm startでサーバーを起動すること。Cloudflare Workersへのデプロイ方法も案内されている。エージェント接続にはWeb UIで生成するマシン接続URLを使う。対応OSはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/mrexodia/toilet-pi.git` と `cd toilet-pi` を実行する。
2. `npm run setup`、続いて `npm start` を実行する。
3. Web UIのMachine setupでマシン接続URLを生成する。
4. Piなら `pi install git:https://github.com/mrexodia/toilet-pi` を実行し、Pi内で `/toilet-pi setup <接続URL>` を実行する。READMEにはOMP、OpenCode、Claude Code、ACPエージェント向けの個別手順もある。

## 変更履歴

- 2027-01-02: 初回登録
