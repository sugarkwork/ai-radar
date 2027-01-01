---
name: "Cera"
genre: "mcp-server"
url: "https://github.com/lingobuilds/cera"
repo: "lingobuilds/cera"
license: "MIT"
stars: 22
language: "TypeScript"
created: "2026-12-29"
updated: "2026-12-30"
forks: 4
open_issues: 4
commits_30d: 53
commit_cadence: "daily"
commits_90d: 53
size_kb: 1438
archived: false
flags: ["unverified"]
risk_notes: "トークン比較は開発元によるCera v0.1.1の特定ワークロードでの3回実行の中央値で、一般的な削減量やプロバイダー請求額を示すものではない。添付READMEは「How It Works」の途中で切れており、見えていない仕様は確認していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/rS_alonewolf/status/2138696693050663200"]
fetched_at: "2027-01-01T00:30:41.307995+00:00"
---

# Cera

## 出来ること

- READMEによると、複数のMCP対応エージェントがプロジェクト単位の記憶タブレットを共有できる。短いbriefの取得、変更確認、キーワード検索、ノートのID指定取得ができ、任意でローカルの意味検索も利用できる。Claude Code、Claude Desktop、Codex、Cursor、Antigravity、Gemini CLI、WindsurfなどをREADMEが対応対象として挙げている。

## 目的・背景

- エージェントを切り替える際にプロジェクトの経緯を説明し直す手間を減らすため、現在の要点を短く保ちつつ、詳細は必要に応じて検索・取得する共有記憶層として説明されている。README掲載の反復参照比較では、10回の読み込みでLite briefは569 tokens、毎回mapとtabletを開く方式は10,448 tokens。測定対象はトルコ語のsandbox内の30プロジェクト・12タスクで、v0.1.1を使った3回の中央値。

## 依存関係

- READMEのQuick StartはNode.js/npmでのインストールを案内している。意味検索は任意機能で、READMEによると別途Pythonインストーラーでmultilingual MiniLMを取得・検証し、専用の隔離Python環境を作成する。

## 実行条件

- READMEには、公開済みv0.1.4 tarballをnpmでグローバルインストールする手順と、ソースからnpm install・build・linkする手順がある。`cera init`でエージェント設定を行い、連携クライアントはstdio経由で`cera mcp`を起動する。Windows PowerShell 5.1ではtarball取得時に`curl.exe`を使う注記がある。意味検索を使わない基本機能の詳細なOS対応表や最低バージョンは、添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `curl -fLO https://github.com/lingobuilds/cera/releases/download/v0.1.4/cera-memory-0.1.4.tgz`、`npm install -g ./cera-memory-0.1.4.tgz`、`cera init`。コンソールを開くには`cera ui`、連携状況とローカルの利用統計を見るには`cera doctor`を実行する。

## 変更履歴

- 2027-01-01: 初回登録
