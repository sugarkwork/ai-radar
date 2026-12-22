---
name: "System One Connector"
genre: "mcp-server"
url: "https://github.com/itsmostafa/system-one-connector"
repo: "itsmostafa/system-one-connector"
license: "MIT"
stars: 368
language: "Go"
created: "2026-09-17"
updated: "2026-12-03"
forks: 42
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 659
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122321417974727144"]
fetched_at: "2026-12-22T01:22:10.409519+00:00"
---

# System One Connector

## 出来ること

- System One APIに対応するモデルへAIエージェントを接続し、yes/no判定（`noul`）、選択肢（`choice`）、尺度評価（`score`）の回答を確率付きで取得します。READMEにはClaude Code、Claude Desktop、Codex、Hermes、piへの接続方法があります。複数の質問や最大500件のレコードを1回の呼び出しで処理できるとREADMEは説明しています。

## 目的・背景

- READMEによると、文章生成型LLMの説明文をエージェントが解釈して判断する代わりに、質問と候補を指定して固定形式の回答・確率を受け取り、しきい値や条件分岐に利用する目的のツールです。READMEはJevの応答が通常0.5秒未満とも説明していますが、これはREADME上の記述であり、独立した実測結果ではありません。

## 依存関係

- READMEは、Node.jsやPythonの実行環境を必要としない単一の静的バイナリと説明しています。接続先に応じてTypeSafe、OpenRouter、Liquid AIなどのAPIキー、または自分でホストするSystem One API互換モデルのエンドポイントを設定します。

## 実行条件

- README記載のインストール用スクリプトはmacOSとLinux向けです。`curl -fsSL https://raw.githubusercontent.com/itsmostafa/system-one-connector/main/install.sh | sh`でインストールし、TypeSafeのキーを設定して`TYPESAFE_API_KEY=your-key evaluate setup mcp`を実行します。READMEには、既存のOpenRouterアカウントを使う場合の`OPENROUTER_API_KEY`設定、ローカルモデル向けの`TYPESAFE_BASE_URL`設定、pi向けの`evaluate setup pi`も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のmacOS/Linux向けコマンドでインストールします: `curl -fsSL https://raw.githubusercontent.com/itsmostafa/system-one-connector/main/install.sh | sh`。
2. TypeSafe APIキーを用意して`TYPESAFE_API_KEY=your-key evaluate setup mcp`を実行し、対応クライアントに登録します。OpenRouterを使う場合は`OPENROUTER_API_KEY`を設定します。
3. エージェントに`evaluate`を使うよう依頼し、判定対象の状態と質問を渡します。READMEの例では、チケット本文を渡して緊急度と担当チームを質問しています。

## 変更履歴

- 2026-12-22: 初回登録
