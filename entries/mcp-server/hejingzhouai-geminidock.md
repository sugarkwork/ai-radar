---
name: "GeminiDock"
genre: "mcp-server"
url: "https://github.com/hejingzhouai/geminidock"
repo: "hejingzhouai/geminidock"
license: "MIT"
language: "Python"
created: "2026-12-12"
updated: "2026-12-22"
commit_cadence: "daily"
commits_30d: 30
commits_90d: 30
size_kb: 380
archived: false
flags: ["unverified"]
risk_notes: "バックグラウンド実行、並行処理、分離、自動回復などの効果はREADME上の作者説明であり、独立した実機検証は未確認。Geminiアプリのサブスクリプション枠の具体的な条件・上限はREADMEに記載がない。"
stars: 1066
forks: 138
open_issues: 5
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132334017878049068"]
fetched_at: "2026-12-26T19:21:55.591855+00:00"
---

# GeminiDock

## 出来ること

- READMEによると、GeminiDockはmacOS版Gemini.appのタスクモードをCLIとstdio MCPから利用するローカルツール。タスクをバックグラウンドへ送信し、結果ファイルを回収する機能や、既存会話への追問、タスク状態の確認を説明している。READMEでは四重のタスク分離機構、複数アカウントの分離、異常時の回復も掲げているが、これらは作者の説明で、独立検証は未確認。

## 目的・背景

- READMEは、コード作業やテスト、文書整理、リポジトリ調査などをGemini.appへ委任し、CodexやClaude Codeなどのホストエージェントからサブエージェントとして利用する用途を案内している。

## 依存関係

- コア機能には、ログイン済みでタスクモードが有効なmacOS版Gemini.appが必要。Python 3.9以上、macOS標準の補助機能API（AXUIElement）、Swiftコンパイラを利用するとREADMEに記載。READMEはコアを第三者依存なしとしている。任意のColab拡張などは別途依存条件がある。

## 実行条件

- README記載のコア対応環境はApple Silicon（arm64）搭載MacとmacOS 15以上。Intel MacおよびWindowsはコア機能の対象外。Gemini.appでタスクモードを利用できるアカウントが必要で、初回にmacOSのアクセシビリティ権限を設定する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リポジトリをcloneして `bash install.sh --add-path` を実行し、`bash scripts/setup-agent.sh --agent codex` または `--agent claude` などでホストを設定する。ホストを再起動し、macOSの「システム設定 → プライバシーとセキュリティ → アクセシビリティ」でgemini-ax-helperと呼び出し元アプリに権限を付与する。その後Gemini.appでタスク用フォルダを関連付け、`geminidock prepare-pool --dir ~/projects --count 2` と `bash scripts/doctor.sh` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
