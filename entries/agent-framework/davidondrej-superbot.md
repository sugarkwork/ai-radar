---
name: "SuperBot"
genre: "agent-framework"
url: "https://github.com/davidondrej/superbot"
repo: "davidondrej/superbot"
license: "MIT"
stars: 716
language: "Rust"
created: "2026-11-15"
updated: "2026-11-15"
forks: 160
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 1930
archived: false
flags: ["unverified"]
risk_notes: "READMEはプロジェクトをearly段階と説明し、承認機能とコンピューター操作は今後の予定としています。Grok Botの内部構成に関する説明は、作者が非公式の推測と明記しています。投稿の「今週公開」はREADMEから確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2124423891582067111"]
fetched_at: "2026-12-26T23:07:11.688542+00:00"
---

# SuperBot

## 出来ること

- 役割ごとのAIボットを作成し、それぞれにチャットとファイルベースのメモリを持たせられます。ボットのスケジュール実行と、ボット間での作業依頼・引き継ぎにも対応するとREADMEに記載されています。実行エージェントとしてClaude Code CLI、Codex CLI、Pi Agentを挙げています。

## 目的・背景

- Grok Botのような、複数のボットがチームとして作業する仕組みをセルフホストで提供するプロジェクトです。READMEはGrok Botの内部構成について、Grok Bot自身から得た情報をもとにした作者の推測であり、公式情報ではないと明記しています。

## 依存関係

- Rustでサーバー、アダプター、CLIを構築するとREADMEに記載されています。実行エージェントとしてClaude Code CLI、Codex CLI、Pi Agentを利用できます。個別の依存パッケージ一覧は提示されたREADMEにありません。

## 実行条件

- READMEのクイックスタートではRustのCargoでreleaseビルドし、`.env.example`を`.env`にコピーして設定後、`botd`を起動します。VPSでのデプロイ方法は`docs/backend.md`を参照するよう案内されています。利用するエージェントCLIは、`botd`と同じユーザーでインストールしてログインする必要があると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで`cargo build --release`を実行し、`.env.example`を`.env`にコピーして必要項目を設定します。環境変数を読み込んで`./target/release/botd`を起動し、Webアプリを開いてSuperBotに話しかけます。利用するエージェントCLIは同じ実行ユーザーでインストール・ログインします。

## 変更履歴

- 2026-12-26: 初回登録
