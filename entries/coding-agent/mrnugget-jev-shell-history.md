---
name: "jev-shell-history"
genre: "coding-agent"
url: "https://github.com/mrnugget/jev-shell-history"
repo: "mrnugget/jev-shell-history"
license: "unknown"
stars: 120
language: "TypeScript"
created: "2026-09-18"
updated: "2026-09-18"
forks: 10
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 213
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122321417974727144"]
fetched_at: "2026-12-22T01:23:06.196652+00:00"
---

# jev-shell-history

## 出来ること

- READMEによると、zshで入力中のコマンドに候補を灰色で表示し、→、^E、Endで受け入れられます。直近の履歴をJevに問い合わせて候補を選び、候補の確率スコアも表示できます。入力が履歴候補の先頭と一致する場合はprefix mode、それ以外はfuzzy modeで判定します。README記載の応答時間は約0.7〜0.9秒で、ほとんどがAPI待ち時間との説明です。実環境での性能は確認していません。

## 目的・背景

- zshにFish風の自動候補表示を加え、過去のコマンド履歴から入力の続きを推定するためのプラグインです。

## 依存関係

- README記載の要件はzsh 5.9以上、Node 22以上、TypeSafe APIキーです。インストール時にnpm installを実行します。

## 実行条件

- READMEでは、APIキーをTYPESAFE_API_KEYに設定してからzshプラグインをsourceする手順を案内しています。履歴候補数はJEV_HISTORY_LIMIT（既定値100）、入力開始文字数はJEV_MIN_CHARS（既定値2）などで設定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone <this repo> ~/.zsh/jev-shell-history`、`cd ~/.zsh/jev-shell-history && npm install`を実行します。`~/.zshrc`に`export TYPESAFE_API_KEY=...`と`source ~/.zsh/jev-shell-history/zsh/jev-shell-history.plugin.zsh`を記載します。

## 変更履歴

- 2026-12-22: 初回登録
