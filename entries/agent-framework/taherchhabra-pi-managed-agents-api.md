---
name: "Pi Managed Agents API"
genre: "agent-framework"
url: "https://github.com/taherchhabra/pi-managed-agents-api"
flags: ["unverified"]
risk_notes: "unverified。実機での動作・再現性は未確認。READMEの実行例と効果は作者による報告。 GitHub APIでライセンスを確認できていません。"
repo: "taherchhabra/pi-managed-agents-api"
stars: 4
forks: 1
open_issues: 0
size_kb: 1404
language: "TypeScript"
created: "2026-11-13"
updated: "2026-11-15"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122947972052771227"]
fetched_at: "2026-12-23T22:23:48.697691+00:00"
---

# Pi Managed Agents API

## 出来ること

- Pi coding agent SDKを使い、Agentの定義、ワークスペースへのタスク送信、セッション状態の保存、進捗記録、生成ファイルの公開を行うAPIとブラウザーコンソール。Dockerでのコード実行と、QEMU/KVM上のLinuxデスクトップ操作を説明している。Windows・macOSのデスクトッププロバイダーは未実装。入力ファイルのアップロードAPI、独自MCP、サブエージェントは現MVPでは未対応。

## 目的・背景

- Agentの実行環境、継続的な文脈、実行記録を自分のインフラで管理するための仕組み。作者はDeepSeekとOpenRouterを使った分析レポート生成やLinux GUI操作の実例を報告している。

## 依存関係

- Pi coding agent SDK、Docker Compose。Linuxデスクトップを利用する場合はQEMU/KVMとMicrosoft HCUを使用する。READMEはOpenAI、Anthropic、OpenRouterのモデルカタログを挙げている。

## 実行条件

- READMEではLinux VPSへのDocker Compose配置を説明。Linuxデスクトップは別のKVMサーバーでも動作する構成。デスクトップのネットワークはOff、Internet、ドメイン許可リストから選択する。Dockerワークスペースのネットワークは無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのGet startedとアプリ内Docsを参照してサービスを配置する。
2. Agentを定義し、ワークスペースを割り当ててタスクを送信する。
3. コンソールでセッションとツール呼び出しを確認し、公開されたoutputsのファイルを取得する。
4. GUI操作ではDesktop assistantを選び、visionモデルを指定してLinux desktopセッションを開始する。詳細はDocs → Linux desktops & HCUを参照。

## 変更履歴

- 2026-12-23: 初回登録
