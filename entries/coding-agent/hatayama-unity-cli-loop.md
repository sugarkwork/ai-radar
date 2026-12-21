---
name: "Unity CLI Loop"
genre: "coding-agent"
url: "https://github.com/hatayama/unity-cli-loop"
repo: "hatayama/unity-cli-loop"
stars: 620
forks: 51
open_issues: 19
size_kb: 164274
language: "C#"
created: "2025-06-15"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/Maxdkhye/status/2134685826500219273"]
fetched_at: "2026-12-21T06:11:05.115618+00:00"
---

# Unity CLI Loop

## 出来ること

- Unity Editor内でコンパイル、テスト、ログ確認、シーン編集、画面取得、入力操作をCLI経由で実行する。READMEによるとV3のhot-reloadはメソッド本体や新規メンバーなどの変更を適用できる。コンストラクターなどはコンパイルが必要。pause-pointはソースを編集せず実行を一時停止し、変数を調べるための機能。uloopの操作対象はEditorに限定される。

## 目的・背景

- AIエージェントがUnityプロジェクトのコンパイル、テスト、原因調査、修正を繰り返すための統合ツール。READMEでは公式Unity CLIとの併用が可能と説明している。

## 依存関係

- V3ではNode.jsのセットアップやポート管理が不要とREADMEに記載されている。プロジェクトごとに導入済みパッケージに合うrunnerが自動取得される。その他の依存関係の詳細は添付READMEでは不明。

## 実行条件

- Unity 2022.3以降。Editor内で動作し、ウィンドウのないBatch Modeも対象。READMEにはClaude Code、Codex、Antigravityの表記がある。ダイアログ操作など一部機能はmacOSとWindowsに限定される。ライセンスはREADME上MIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 元投稿ではUnity Package ManagerのGit URLからパッケージを追加し、Unity CLI LoopのSettingsでCLIと対応Agent Skillsを導入する手順を案内している。添付READMEで確認できる開発操作はcompileでコンパイル、run-testsでテスト、get-logsでログ確認。必要に応じてpause-pointやhot-reloadを利用する。具体的なGit URLと引数は添付READMEでは確認できない。

## 変更履歴

- 2026-12-21: 初回登録
