---
name: "Skydive CLI"
genre: "coding-agent"
url: "https://github.com/Wangnov/skydive-cli"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿のOpenAI Skydiveという表現に対し、対象CLIのREADMEはOpenAIと提携していない独立プロジェクトと明記している。 OpenAI非公式の独立プロジェクト。READMEによれば未文書化のクライアント形式に依存し、将来変更される可能性がある。照合済みの応答も内容の正しさは保証しない。投稿にある速度改善値やGPT-6.3 Astraとの組み合わせは添付READMEでは確認できない。"
repo: "Wangnov/skydive-cli"
stars: 7
forks: 1
open_issues: 0
size_kb: 1928
language: "C#"
created: "2026-12-15"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135253263565914160"]
fetched_at: "2026-12-22T13:18:15.990866+00:00"
---

# Skydive CLI

## 出来ること

- Codexなどのローカルシェルを使えるエージェントから、ChatGPTデスクトップアプリのSkydiveにタスクを送信し、照合した応答をJSONで取得する。macOSでは任意で画面スナップショットも取得できる。Windowsはテキスト応答のみ。

## 目的・背景

- READMEによれば、リクエストのダイジェスト、ランダムな終端マーカー、タスクIDなどを用いて応答を照合する。照合できない場合は成功として扱わない。応答内容が正しいかは重要な操作の前に元資料と照合する。

## 依存関係

- ChatGPTデスクトップアプリのSkydiveと、対応するCLI。自動送信にはmacOS AccessibilityまたはWindows UI Automationによるアプリ操作が必要。

## 実行条件

- macOS 14以上（Apple Silicon / Intel）、Windows 10 22H2以上（x64）。Linux、WSL、Windows ARMネイティブは非対応。Skydiveの初期設定を済ませ、画面をロック解除しておく。自動送信にはWindowsで同一アカウントの管理者端末が必要になる場合がある。タスク送信はアカウントの利用枠を消費する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npm install -g skydive-skill`。ChatGPTデスクトップアプリでSkydiveを開き、初期設定後に `skydive --version`、`skydive status` で確認する。送信例は `skydive run 'Return exactly Il1i-LI0O-83. Do not open or change anything.'`。実際にタスクを送信するため利用枠を消費する。タイムアウト時はタスクが停止したとは限らず、`skydive result ID` で確認する。

## 変更履歴

- 2026-12-22: 初回登録
