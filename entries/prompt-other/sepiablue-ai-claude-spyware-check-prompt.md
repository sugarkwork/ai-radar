---
name: "Claude Spyware Check Prompt"
genre: "prompt-other"
url: "https://github.com/sepiablue-ai/claude-spyware-check-prompt"
repo: "sepiablue-ai/claude-spyware-check-prompt"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-12-31"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 16
archived: false
flags: ["unverified"]
risk_notes: "Umber Finch等の動作や送信に関する背景説明と実環境での検出例はREADME上の作者の記述で、独立確認されていない。検査結果の正確性・再現性も未確認。ローカルファイルだけでは送信された内容を復元できないとREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/sep_is_heim/status/2138603600817602878"]
fetched_at: "2026-12-31T19:58:30.925056+00:00"
---

# Claude Spyware Check Prompt

## 出来ること

- Claude Desktopおよび関連するAnthropicツールが作成・変更したファイル、ログ、ブラウザーNative Messaging manifest、バックグラウンドサービス、設定項目を、PC上で読み取り専用で検査するためのプロンプト。READMEはWindowsとmacOSを対象としており、WindowsのMSIX版については `%LOCALAPPDATA%\Claude-Data\claude_*` のデータパスも検査対象に含めると説明している。

## 目的・背景

- READMEは、Umber Finch、Glistening Summit、Siftやブラウザー連携機能について報告・説明している。これらの動作や送信に関する説明はREADMEの記述として扱い、独立確認済みの事実とはみなさない。READMEによれば、ローカルファイルだけでは送信された内容そのものを復元できず、Siftはローカルファイルが見つからなくてもclaude.aiのWeb側で読み込まれる場合がある。

## 依存関係

- ローカルファイルへの読み取りアクセスを持つ、Claude以外のAIエージェントが必要。READMEはCodex、Antigravity、Gemini CLI、およびClaude以外のモデルを使うCursor/Windsurfを例示し、Claude Code、Claude Desktop、Claudeモデルでは実行しないよう指定している。

## 実行条件

- README記載の対象OSはWindows/macOS。プロンプトは読み取り専用の検査を指示し、削除・変更・プロセス停止をしないこと、秘密情報を出力しないことを指示すると説明されている。実行には利用するエージェント側のローカル読み取りアクセスが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 希望する言語の `prompts/en.md`、`prompts/ja.md`、`prompts/zh-CN.md` を開き、Claude以外でローカル読み取りアクセスを持つエージェントに貼り付けて実行する。共有前にユーザー名、ローカルパス、トークン、アカウントIDが出力に含まれていないか確認する。

## 変更履歴

- 2026-12-31: 初回登録
