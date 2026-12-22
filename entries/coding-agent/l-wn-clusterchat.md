---
name: "ClusterChat"
genre: "coding-agent"
url: "https://github.com/l-wn/ClusterChat"
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値と性能に関する説明は作者による報告で、独立した測定結果ではありません。"
repo: "l-wn/ClusterChat"
stars: 69
forks: 5
open_issues: 3
size_kb: 34813
language: "JavaScript"
created: "2026-10-09"
updated: "2026-12-18"
archived: false
license: "AGPL-3.0"
commits_30d: 67
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134185221578691004"]
fetched_at: "2026-12-22T12:14:36.444052+00:00"
---

# ClusterChat

## 出来ること

- 公式READMEによると、複数のブラウザーまたはCLIノードでGPUメモリーを共有し、WebGPUとWebRTCを使ってモデル推論を分散できます。ブラウザーでチャットでき、CLIからはローカルのAnthropic Messages互換およびOpenAI Chat Completions互換APIを公開してコーディングエージェントなどから利用できます。対応モデルとブラウザーはREADME記載の一覧を参照してください。

## 目的・背景

- READMEでは、複数の端末にモデルのレイヤー範囲を分配して推論する仕組みとして説明されています。通信はWebRTCデータチャネルを使い、READMEによるとシグナリングサーバーはプロンプト、応答、activationsを参照しません。招待リンクを知るGPUピアは処理中のトークンを扱うため、READMEは信頼できる相手だけを招待し、公開デモに機密情報や非公開コードを送らないよう案内しています。

## 依存関係

- CLIにはNode.js 18以降が必要です。CLIからGPUを貸し出す場合はDawnを使い、READMEにはVulkan、D3D12、Metalが記載されています。

## 実行条件

- ブラウザーでGPUを貸し出す場合、README記載の条件はChromeまたはEdge 113以降（Windows、macOS、ChromeOS、Android。LinuxではWebGPUの有効化が必要な場合あり）、Safari 26以降（macOS、iPhone、iPad）、Firefox（Windows 141以降、Apple Silicon搭載macOS 145以降）です。GPUを貸し出さずチャットに参加する場合は、READMEによると現代的なブラウザーを利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ブラウザーで https://clusterchat.io/create を開き、クラスタを作成して招待リンクを取得します。公開デモは https://clusterchat.io/chat から参加できます。
2. Node.js 18以降の端末で、招待リンクを引用符で囲んで実行します: `npx clusterchat@latest connect '<招待リンク>'`。引用符がないとシェルが`&`でURLを分割し、別の空クラスタに接続する場合があるとREADMEは注意しています。公開デモへの接続は `npx clusterchat@latest connect demo` です。
3. CLI接続中に別の端末からエージェント設定を行います。例: `npx clusterchat@latest setup opencode --write`。READMEにはClaude Code起動例 `npx clusterchat@latest claude` もあります（32Kコンテキストのクラスタが必要）。

## 変更履歴

- 2026-12-22: 初回登録
