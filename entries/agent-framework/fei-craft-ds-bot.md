---
name: "DS Bot"
genre: "agent-framework"
url: "https://github.com/Fei-Craft/DS-Bot"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は10種類のプログラミングAgentと記載。READMEは組み込み24 CLIとカスタムCLIと記載しており、掲載数はREADMEに合わせた。"
repo: "Fei-Craft/DS-Bot"
stars: 11011
forks: 1142
open_issues: 843
size_kb: 560920
language: "JavaScript"
created: "2026-10-07"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TiagerBao/status/2133522356790567388"]
fetched_at: "2026-12-25T04:50:42.063126+00:00"
---

# DS Bot

## 出来ること

- 長期稼働するボットごとにモデル、指示、作業フォルダー、権限を設定できる。READMEによると、Claude Code、Codex CLI、Gemini CLIなどをローカルエージェントとして接続できる。グループではメンバーへの並列依頼、共有タスクボード、共有メモリを利用できる。

## 目的・背景

- DeepSeek Harness（DSH）をベースに、複数のボットを作成して会話や共同作業を行うためのオープンソースプロジェクト。READMEではデスクトップアプリとDSHプラグインの両形態を案内している。

## 依存関係

- デスクトップ版は固定バージョンのDSHを同梱する。DSHプラグイン版はDSHの事前導入と少なくとも1つのモデル設定が必要。DSH Web版の手順にはNode.js 22.19以降とpnpmが必要と記載されている。ローカルエージェントには各CLIの導入と固有の認証が必要。

## 実行条件

- デスクトップ版はWindows、macOS、Linuxに対応。Docker向け手順はdocker/README.mdを参照。Privateボットは他のボットから隔離されるが、OSサンドボックスではなく、シェルとネットワークへのアクセスは残り、会話はモデル提供者に送信される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesまたはdsbot.appからOS用デスクトップ版を取得する。2. 起動してSettingsでモデルを設定する。3. Main BotのChiefに依頼し、必要なボットやグループを作成する。

## 変更履歴

- 2026-12-25: 初回登録
