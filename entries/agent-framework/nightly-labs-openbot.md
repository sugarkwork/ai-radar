---
name: "OpenBot"
genre: "agent-framework"
url: "https://github.com/nightly-labs/openbot"
repo: "nightly-labs/openbot"
license: "unknown"
stars: 9770
language: "TypeScript"
created: "2026-08-12"
updated: "2026-11-22"
forks: 961
open_issues: 4079
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 343748
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、エージェントは初回同意後に danger-full-access と approvalPolicy: never で動作し、ファイル変更、コマンド実行、ネットワーク利用、ブラウザー操作を実行できる。信頼できるエージェントとタスクに限るようREADMEが警告している。READMEのライセンスバッジは PolyForm Noncommercial 1.0.0 を示す一方、取得済みAPIデータではライセンスが unknown。ライセンス本文は今回確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119561854280175823"]
fetched_at: "2026-11-22T15:10:13.853694+00:00"
---

# OpenBot

> 出典の確認日時: 2026-11-22 15:09 UTC ～ 2026-11-22 15:10 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Codex App Server、Claude Code、Grok CLI、OpenCode、Gemini、Cursor CLI、Cline CLI、Kimi Code CLI、Devin CLI、GitHub Copilot CLI、Mistral Vibe、Hermes Agentなどを接続し、各エージェントに個別のワークスペースと会話を用意するデスクトップアプリ。ローカルキュー、ファイル転送、埋め込みブラウザー、エージェント間メッセージ、共有チャンネルチャットなどを備える。カスタムOpenAI互換エンドポイントとACPエージェントにも対応するとREADMEに記載されている。

## 目的・背景

- 永続的なAIチームメイトを扱うローカルファーストのデスクトップワークスペースとして説明されている。ローカルファーストだがオフライン専用ではなく、接続先エージェントや閲覧ページ、導入プラグインがネットワークを利用する場合がある。

## 依存関係

- 利用するエージェントやモデルプロバイダーに接続する。READMEでは、CodexはOpenAI、ClaudeはAnthropic、GrokはxAI、GeminiはGoogleなどに接続すると説明している。Linux AppImageはfuse3のfusermount3を使用する。Geminiサインインにはデスクトップブラウザーとxdg-utilsが必要とされる。

## 実行条件

- README記載の対応環境は、macOS 13以降（Apple siliconまたはIntel）、Windows 10以降（x64）、Linux（x64またはarm64 AppImage）。Linuxのリモートデスクトップ機能はX11のx64環境向けで、Waylandとarm64 AppImageでは利用できない。Ubuntu 23.10以降とDebian 13ではAppArmorプロファイルの導入手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからOS・CPUに合うインストーラーまたはAppImageを取得して起動する。Linux AppImageは実行権限を付けて起動する。Ubuntu 23.10以降またはDebian 13では、README記載のAppArmorプロファイル導入手順を確認する。READMEはLinuxサーバー向けインストール、Docker、Nixの手順も案内している。

## 変更履歴

- 2026-12-05: 初回登録
