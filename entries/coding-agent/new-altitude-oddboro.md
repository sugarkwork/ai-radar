---
name: "Oddboro"
genre: "coding-agent"
url: "https://github.com/New-Altitude/Oddboro"
repo: "New-Altitude/Oddboro"
license: "Apache-2.0"
stars: 100
language: "TypeScript"
created: "2026-11-02"
updated: "2026-12-08"
forks: 24
open_issues: 81
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 100
size_kb: 114949
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124359722417447215"]
fetched_at: "2026-12-26T19:02:10.304855+00:00"
---

# Oddboro

## 出来ること

- AIワーカー「Odds」が働く個人用の仮想オフィス。フロア上の位置でワーカーの状態を表示し、選んだOffice Managerがエージェント間の作業を追跡する。ネイティブのCodexまたはClaude Codeのプロジェクト会話をオフィス内で開き、Oddと共有できる。内蔵データベースの台帳は通常の語句で検索でき、意味検索にはSetupから140 MBのモデルを取得して利用する。意味検索モデルはコンピューター上で実行され、検索データはコンピューター外へ送られないとREADMEに記載されている。

## 目的・背景

- 1人の所有者が複数のAIエージェントの作業をオフィス画面で把握するためのアプリ。READMEでは、最初のOddとして利用者がOffice Managerを選ぶと説明されている。

## 依存関係

- ソースから実行する場合、Node.js 24以降とClaudeプランまたはAnthropic APIキーが必要。Setupは必要なものをインストールし、Claude Codeをインストールまたはサインインさせる。PyPI由来のツールはuvで実行し、uvがない場合はアプリが通知する。意味検索にはSetupから取得する140 MBの検索モデルが必要。外部Postgresを使う場合はPostgres 15以降とpgvectorが必要。

## 実行条件

- Mac、Linux、Windowsで利用可能。ソース実行はWindows 10以降にも対応し、WindowsではGit for Windowsがgitを提供する。アプリ版はoddboro.com/releasesから入手できる。ソース実行はリポジトリをcloneし、npm run setupを実行する。Setupはログイン時にもオフィスを起動する設定を行い、ブラウザーで初期設定を案内する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース実行手順：`git clone https://github.com/New-Altitude/Oddboro.git oddboro`、`cd oddboro`、`npm run setup`。その後ブラウザーでClaude Codeの設定またはサインイン、名前、Office Manager、オフィス、タイムゾーンを設定する。

## 変更履歴

- 2026-12-26: 初回登録
