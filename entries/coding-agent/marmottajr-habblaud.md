---
name: "Habblaud"
genre: "coding-agent"
url: "https://github.com/marmottajr/habblaud"
repo: "marmottajr/habblaud"
license: "MIT"
stars: 1829
language: "TypeScript"
created: "2026-10-06"
updated: "2027-01-01"
forks: 470
open_issues: 50
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22151
archived: false
flags: ["unverified"]
risk_notes: "ローカル動作、外部通信の有無、各エージェント連携の実用性は独立確認していない。READMEの機能・プライバシー記述は作者の説明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Chenfacai0/status/2126460310035005658"]
fetched_at: "2027-01-02T00:44:25.822993+00:00"
---

# Habblaud

## 出来ること

- プロジェクトごとに部屋を作り、エージェントの活動、サブエージェントの作業や成果の受け渡し、許可・回答待ち、実行中コマンドの経過時間をオフィス画面で可視化する。作者の説明では、完了時の演出やClaude Codeアカウントの5時間・週次使用量表示にも対応する。

## 目的・背景

- 複数プロジェクトで動くエージェントの状況や、ユーザーの許可・回答を待っている状態を把握しやすくするための仮想オフィス。

## 依存関係

- README記載の実行環境はNode.js 22.12以上とnpm。Dockerで動かす場合はDocker Desktop、またはDocker EngineとCompose v2が必要。READMEはサーバーにNode組み込みモジュール以外の実行時依存関係はないと説明している。

## 実行条件

- README記載の対応OSはmacOS、Linux、Windows 10/11。Claude Codeのインストールが要件で、mod利用時はClaude Code 2.1.287以降とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneして `npm install` を実行し、Dockerなら `npm run docker:up`、Node.jsなら `npm run build` の後に `npm start` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
