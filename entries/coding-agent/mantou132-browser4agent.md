---
name: "browser4agent"
genre: "coding-agent"
url: "https://github.com/mantou132/browser4agent"
repo: "mantou132/browser4agent"
license: "MIT"
stars: 54
language: "JavaScript"
created: "2026-04-30"
updated: "2026-12-22"
forks: 7
open_issues: 3
commits_30d: 45
commit_cadence: "daily"
commits_90d: 69
size_kb: 3188
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明とベンチマーク値は作者側の記載であり、独立した動作・性能検証は未実施。エージェントにはブラウザーのログイン状態やページ操作権限が渡るため、READMEは信頼できるエージェントとツールセットのみ接続するよう注意している。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135303580680901042"]
fetched_at: "2026-12-22T21:37:35.359250+00:00"
---

# browser4agent

## 出来ること

- Chrome、Edge、Firefoxの既存タブやログイン済みセッションを、MCPまたはCLI Skill経由でAI Agentから利用するブラウザー拡張機能とNative Host。ページ内容、Cookie、localStorage、エラー、スクリーンショットの取得や、タブ上でのスクリプト実行、Chromium CDPコマンドに対応するとREADMEに記載されている。ページツールはサイト固有のデータを構造化して返す仕組みで、ツールセットを拡張機能のマーケットプレイス、CLI、設定画面から購読できる。README記載のベンチマークでは、YouTubeの60分講演から字幕1,162行を約1秒で取得し、約700コメントのHacker Newsスレッドではget_threadが719件を約84k tokensで返すとしている。これらの数値は作者の説明であり独立測定ではない。

## 目的・背景

- 別のAIブラウザーを用意せず、普段使うブラウザーのタブとログイン状態をAgentに利用させることを目的としてREADMEで説明している。MCPクライアントまたはCLI SkillからローカルNative Hostへ接続し、Native Messagingを介して拡張機能と通信する構成。READMEによれば、Native Hostと拡張機能の通信はローカルで行われ、クラウド中継やテレメトリーはない。

## 依存関係

- ブラウザー拡張機能、Native Host/CLI、対応するAI Agentが必要。MCPクライアントを設定するか、CLI Skillを導入する。ソースからビルドする場合、拡張機能はpnpm、Native HostはRust/Cargoを使う手順がREADMEにある。

## 実行条件

- README記載の対応ブラウザーはChrome、Edge、Firefox。macOS/LinuxではHomebrew、WindowsではWinGetまたはScoopでNative Host/CLIを導入する例がある。拡張機能のストア導入後にbrowser4agentを一度実行してNative Hostを登録し、セットアップ画面でMCPまたはCLI Skillを設定する。READMEには、バイナリはコード署名されていないとの注意もある。

対応言語: READMEではAgentとブラウザーの対応は説明されているが、ページ内容を扱う自然言語の対応範囲は明記されていない。不明。（出典: https://github.com/mantou132/browser4agent）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Chrome Web Store、Edge Add-ons、Firefox Add-onsのいずれかから拡張機能をインストールする。2. macOS/Linuxでは`brew install mantou132/tap/browser4agent`、Windowsでは`winget install --id Mantou.Browser4Agent --exact`（またはREADME記載のScoop手順）でNative Host/CLIを導入する。3. `browser4agent`を一度実行して登録し、セットアップ画面でMCPを設定するかCLI Skillを導入する。ページツールを使う場合は、拡張機能内マーケットプレイス、`browser4agent --subscribe-toolset`、または設定画面からツールセットを購読する。

## 変更履歴

- 2026-12-22: 初回登録
