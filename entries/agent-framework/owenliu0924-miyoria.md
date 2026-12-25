---
name: "Miyoria"
genre: "agent-framework"
url: "https://github.com/owenliu0924/Miyoria"
repo: "owenliu0924/Miyoria"
license: "unknown"
stars: 98
language: "TypeScript"
created: "2026-11-02"
updated: "2026-12-22"
forks: 3
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 38535
archived: false
flags: ["unverified"]
risk_notes: "READMEは開発初期で頻繁に変更され、設定・DBスキーマ・CLIが予告なく変わる場合があり、現時点では利用を推奨しないと明記。リポジトリのライセンスは確認できず不明。機能説明はREADMEの記述であり、独立した動作確認ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123763291931787767"]
fetched_at: "2026-12-25T22:41:46.296851+00:00"
---

# Miyoria

## 出来ること

- READMEの説明では、Discord上で会話し、ボイス参加、リクエスト曲の歌唱、配信を行うAI VTuber。周囲の状況や自身の状態を見て行動を選び、低リスク行動は即時実行、リスクのある行動は自己レビュー、不確かな場合は所有者に確認する構成とされる。DiscordメンバーはDMや話しかけられることを拒否できる。これらはREADMEに記載された機能説明で、独立した動作確認はしていない。

## 目的・背景

- 友人グループのDiscordに常駐し、会話や音声参加などを自律的に行うAI VTuberを構成するプロジェクト。READMEは開発初期で、現時点では利用を推奨しないとしている。

## 依存関係

- READMEに記載された主要な構成要素はNode.js 24、TypeScript、Pythonワーカー、SQLite、Discord。セットアップにはDiscord bot tokenとLLM API keyが必要。ワーカーの環境構築にはuvを使う。GPUはテキストチャットには不要とされ、GPUを使うPythonワーカーは別サービスとして説明されている。

## 実行条件

- README記載の基本手順は、リポジトリをcloneして`node scripts/setup.mjs`を実行し、続けて`pnpm dev up`で起動する。Node.js 24、Discord bot token、LLM API keyが必要。管理パネルを使う場合は`pnpm build:web`を実行する。初期セットアップはテキストのみ・GPUなしで行えるとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone <this repo> && cd Miyoria` → `node scripts/setup.mjs` → `pnpm dev up`。READMEでは`setup.mjs`がpnpmを確認し、パッケージをインストールしてから`miyoria init`を実行すると説明している。複数マシン構成では、各マシンで`miyoria init`、必要なサービスを`miyoria add`、不足条件を`miyoria doctor`で確認してから`miyoria up`を実行する手順も掲載されている。

## 変更履歴

- 2026-12-25: 初回登録
