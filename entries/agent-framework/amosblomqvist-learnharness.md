---
name: "LearnHarness"
genre: "agent-framework"
url: "https://github.com/amosblomqvist/learnharness"
repo: "amosblomqvist/learnharness"
license: "AGPL-3.0"
stars: 19482
language: "TypeScript"
created: "2026-10-16"
updated: "2026-12-27"
forks: 2267
open_issues: 1103
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18595
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2125103368716824837"]
fetched_at: "2026-12-27T22:21:15.673547+00:00"
---

# LearnHarness

## 出来ること

- 現在の理解度を測り、目標までの依存関係を計画して、回答や考え方に応じたレッスンと練習を行う学習用エージェントハーネス。知識を命題と推論のつながりとして保存し、後のセッションで参照できる。ファイル添付、バックグラウンド調査、図解やインタラクティブな説明の作成にも対応するとREADMEに記載されている。

## 目的・背景

- 説明を提示するだけでなく、利用者の回答や思考から次に必要な内容を決め、段階的な理解と練習につなげることを目的としている。READMEでは、学習内容をセッション間で引き継ぐ知識グラフも説明されている。効果の独立した実測は確認していない。

## 依存関係

- 利用するモデルやサービスは設定したプロバイダー、CLI、サブスクリプション、ローカル環境などによる。外部モデル利用時はタスクに必要なコンテキストがプロバイダーへ送信される。開発セットアップにはnpm、npm ci、npm run plugins:setupが記載されている。

## 実行条件

- README記載のデスクトップ配布対象はmacOS（Apple Silicon）、Windows（x64）、Linux（x64）。モデル利用にはプロバイダーAPIキー、対応サブスクリプション接続、Claude Code CLI、またはカスタムOpenAI互換エンドポイントなどを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式サイトまたはGitHub ReleasesからOSに合うアプリを入手して起動し、利用するモデル接続を設定する。その後、理解したい内容でセッションを開始する。LinuxではAppImageを実行可能にするか、Debian/Ubuntu向けdebをインストールする。

## 変更履歴

- 2026-12-27: 初回登録
