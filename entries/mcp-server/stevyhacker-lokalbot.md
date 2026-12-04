---
name: "LokalBot"
genre: "mcp-server"
url: "https://github.com/stevyhacker/LokalBot"
flags: ["unverified"]
risk_notes: "Windows 10/11 x64とLinux x86_64はREADMEでalphaとされています。組み込みAIをオフラインで使うにはモデルのダウンロードが必要です。"
repo: "stevyhacker/LokalBot"
stars: 132
forks: 20
open_issues: 17
size_kb: 732695
language: "Swift"
created: "2026-06-23"
updated: "2026-12-01"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120397688009089306"]
fetched_at: "2026-12-01T18:17:08.086441+00:00"
---

# LokalBot

## 出来ること

- 会議の記録、文字起こし、メモなどを検索できます。READMEは、Claude Code・CodexなどのエージェントがCLIまたはstdioのMCPサーバーからライブラリを読み取れると説明しています。エージェントのアクセスは初期状態で無効で、利用者が有効化し、読み取り対象を選びます。

## 目的・背景

- READMEでは、会議内容や見聞きした情報をまとめて検索する、ローカル優先の個人用コンテキストエンジンとして紹介されています。

## 依存関係

- README記載の導入方法はmacOSでHomebrew、WindowsでScoop、Debian/Ubuntuでapt、Fedoraでdnfなどです。組み込みAIはモデルをダウンロードした後ならオフラインで動作するとREADMEは説明しています。

## 実行条件

- README記載の対象はmacOS（Apple Silicon、macOS 15以降）、Windows 10/11 x64（alpha）、Linux x86_64（alpha）です。iOS/iPadOS 18以降とAndroid 10以降のコンパニオンアプリも記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSでは `brew install --cask stevyhacker/tap/lokalbot`。Windowsでは `scoop bucket add lokalbot https://github.com/stevyhacker/scoop-bucket` の後に `scoop install lokalbot/lokalbot`。エージェント連携は、macOSなら `claude mcp add lokalbot -- /Applications/LokalBot.app/Contents/Helpers/lokalbot-cli mcp`、Windows/Linuxなら `lokalbot-cli` をPATHに置いて `claude mcp add lokalbot -- lokalbot-cli mcp` とREADMEにあります。

## 変更履歴

- 2026-12-04: 初回登録
