---
name: "Gemini Web Bridge"
genre: "model-serving"
url: "https://github.com/TKY-27/gemini-web-bridge"
flags: ["unverified"]
risk_notes: "READMEはEducational Purposes Onlyと表示しています。GoogleアカウントのセッションCookieを使う手順があり、READMEはCookieがアカウントへのアクセス権を与えると説明しています。登録・API呼び出しや実機検証は行っていません。"
repo: "TKY-27/gemini-web-bridge"
stars: 192
forks: 13
open_issues: 0
size_kb: 4867
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137035770028236807"]
fetched_at: "2026-12-27T17:05:29.472741+00:00"
---

# Gemini Web Bridge

## 出来ること

- ローカルのOpenAI互換バックエンドを介して、Gemini WebモデルをPi、DeepSeek Harness、Hermes、Codex CLI、OpenCode 2.x、Mistral Vibe、Aiderなどから利用するためのゲートウェイです。READMEには、組み込みLocal AgentおよびMCPサーバーから、ファイルや外部CLI、Headless Blender、ブラウザー操作、Computer Use、MCPを扱う機能も記載されています。これらはREADME上の説明であり、独立した動作確認はしていません。

## 目的・背景

- クライアントとローカルのOpenAI互換バックエンドの間にループバックゲートウェイを置き、Gemini Webモデルを利用できるようにする構成です。READMEによると、既定モデルや他のプロバイダー、ツール実行、権限確認は変更されません。

## 依存関係

- README記載の基本要件はNode.js 24以上とnpmです。DeepSeek HarnessにはNode.js 24.9以上が必要です。macOS/Linuxで通常の初回インストールを行う場合はmakeとcurlが必要で、同梱バックエンドをソースからビルドする場合はGit、Go 1.27以上、pnpmも必要です。

## 実行条件

- READMEではmacOS/LinuxとWindowsの手順を案内しています。macOS/Linuxではmake installがlaunchdまたはsystemdのユーザーサービスを登録します。Windowsの手順はExperimentalとされ、ローカルバックエンドを先に起動し、ゲートウェイをフォアグラウンドで実行します。arm64/x64のmacOS/LinuxではPREBUILT=1を使う手順もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneしてディレクトリへ移動し、macOS/Linuxではmake install、Windowsではnode integrations/windows.mjsを実行します。利用するクライアントを再起動して新しいチャットを開始し、各クライアントのモデル選択手順に従います。Googleアカウントを使う場合のCookie取り込み手順もREADMEにありますが、Cookieはアカウントへのアクセス権を与えると説明されているため、取り扱いには注意が必要です。

## 変更履歴

- 2026-12-27: 初回登録
