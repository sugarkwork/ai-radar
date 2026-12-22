---
name: "Passenger"
genre: "other"
url: "https://github.com/Zaneris/passenger"
repo: "Zaneris/passenger"
stars: 2398
forks: 165
open_issues: 165
size_kb: 311146
language: "C#"
created: "2026-10-11"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/BIGBULLapp/status/2121623607763710112"]
fetched_at: "2026-12-21T08:59:08.975494+00:00"
---

# Passenger

## 出来ること

- C#/.NETのデバッグ、呼び出し履歴の遡及、行ごとの値の表示、Hot Reload、CPU・メモリのプロファイリングを統合するIDE。READMEによると、ComposeやAspireの.NETサービスのデバッグ、MCP経由でのエージェント操作にも対応する。機能は作者の説明に基づく。

## 目的・背景

- コード編集、実行時の調査、プロファイリングを同じIDEで行うためのツール。作者は記録した呼び出しの引数・戻り値・例外を停止位置から遡って確認できると説明している。

## 依存関係

- IDEは同梱の.NET 11ランタイムで動作し、対象プロジェクトは.NET 8以降。READMEではSharpDbgとICorDebugSharpを起点とするICorDebug上のデバッガーを使用すると説明している。プロジェクトによって対応SDKが必要。

## 実行条件

- 作者による対応OSはWindows、macOS、Linux。データブレークポイントはWindows x64でランタイムが対応する場合に利用可能。MITライセンス。実機での動作や性能は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式サイトのDownload（https://passenger-ide.net/#download）から対象OSの配布物を取得する。IDEで.NETプロジェクトを開き、デバッグを開始する。稼働中のプロセスを調べる場合はRun → Attach to Process（Windows/LinuxはCtrl+Alt+P、macOSは⌘⌥P）で対象を選ぶ。停止後はStep Backで記録された呼び出しを遡る。コードを編集するとHot Reloadを試み、適用できない変更はProblemsに理由が表示される。

## 変更履歴

- 2026-12-22: 初回登録
