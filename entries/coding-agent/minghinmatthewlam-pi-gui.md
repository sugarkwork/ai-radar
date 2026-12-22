---
name: "pi-gui"
genre: "coding-agent"
url: "https://github.com/minghinmatthewlam/pi-gui"
repo: "minghinmatthewlam/pi-gui"
license: "MIT"
stars: 1561
language: "TypeScript"
created: "2026-03-20"
updated: "2026-11-02"
forks: 246
open_issues: 52
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 20247
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134906930493624721"]
fetched_at: "2026-12-21T16:49:35.015176+00:00"
---

# pi-gui

## 出来ること

- Pi coding agentのデスクトップシェル。複数のスレッドを並行して実行し、必要に応じてGit worktreeを使える。変更差分の確認、ステージング、統合ターミナル、ファイルエクスプローラー、エディター、スケジュール実行、SkillsやExtensionsの切り替えなどを備える。READMEでは、セッション・モデル・認証・ツールはPiを通じて動作し、Pi CLIの設定を引き継ぐと説明されている。

## 目的・背景

- Pi coding agentのランタイムを利用するElectron製デスクトップアプリ。独自のエージェントではなく、Piのセッションファイルや設定を共有するデスクトップシェルとして説明されている。

## 依存関係

- アプリは@earendil-works/pi-coding-agent上に構築される。開発時はNode.js 22.19以降と、corepack経由のpnpmが必要。

## 実行条件

- README記載の対応環境はmacOS（Apple Silicon）、Linux（x64）、Windows（x64）。配布リリースからmacOS用.dmg、Linux用.AppImageまたは.deb、Windows用.exeを入手できる。Windows版はコード署名されておらず、SmartScreenの確認が表示される場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart: 1. pi-guiをインストールして起動する。2. Settings → ProvidersでOAuthまたはAPIキーを使ってモデルプロバイダーに接続する。3. ローカルのプロジェクトフォルダーをworkspaceとして追加する。4. New threadを選び、LocalまたはWorktreeを指定して最初のプロンプトを送る。

## 変更履歴

- 2026-12-22: 初回登録
