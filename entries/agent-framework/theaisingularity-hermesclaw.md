---
name: "HermesClaw"
genre: "agent-framework"
url: "https://github.com/TheAiSingularity/hermesclaw"
repo: "TheAiSingularity/hermesclaw"
license: "MIT"
stars: 77
language: "Shell"
created: "2026-03-30"
updated: "2026-04-24"
forks: 14
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5206
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・セキュリティ特性は作者側の説明です。実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135586249020694801"]
fetched_at: "2026-12-23T05:46:07.577855+00:00"
---

# HermesClaw

## 出来ること

- READMEでは、Hermes AgentをNVIDIA OpenShellのサンドボックス内で実行する構成を説明しています。Docker Composeによる起動、ローカルGGUFモデルを使ったllama.cpp経由の推論、ポリシー設定、永続メモリ、スキル、MCP連携などが機能として挙げられています。これらの機能やサンドボックスの強制特性はREADMEでの作者側の説明です。

## 目的・背景

- READMEによると、Hermes AgentをOpenShell内に置き、ネットワーク、ファイルシステム、プロセス、推論経路に制約を設けることを目的としたコミュニティ実装です。

## 依存関係

- README記載の推奨導入ではDocker、Git、curlが必要です。Docker Desktop（macOS / Windows）またはLinux上で稼働するdockerdが必要とされています。例のモデルはHugging Faceから取得するGGUFファイルで、推論サーバーにllama.cppのllama-serverを使います。OpenShellサンドボックス手順にはLinux、NVIDIA GPU、OpenShellが必要と記載されています。

## 実行条件

- READMEの通常手順は、ホストでllama-serverをポート8080、コンテキスト長32768で起動し、その後 `~/.hermesclaw` で `docker compose up -d` を実行して `hermesclaw chat "hello"` を呼び出します。記載例のQwen3 4B GGUFは約2.5 GBです。OpenShell手順はLinux + NVIDIA GPUが前提です。手順の実用性・再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：
1. `curl -fsSL https://raw.githubusercontent.com/TheAiSingularity/hermesclaw/main/scripts/install.sh | bash` を実行します。前提条件はDocker、Git、curl、および起動中のDocker環境です。
2. 例としてQwen3 4B GGUFを `~/.hermesclaw/models/Qwen3-4B-Q4_K_M.gguf` にダウンロードします。
3. macOSでは `brew install llama.cpp` を実行し、`llama-server -m ~/.hermesclaw/models/Qwen3-4B-Q4_K_M.gguf --port 8080 --ctx-size 32768 -ngl 99` でサーバーを起動します。READMEはLinuxではllama.cppをソースからビルドするとしています。
4. `cd ~/.hermesclaw && docker compose up -d` の後、`hermesclaw chat "hello"` を実行します。
以上はREADMEに掲載された手順であり、実行検証はしていません。

## 変更履歴

- 2026-12-23: 初回登録
