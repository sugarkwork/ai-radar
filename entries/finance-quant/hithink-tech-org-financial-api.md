---
name: "同花顺金融数据（Financial-API）"
genre: "finance-quant"
url: "https://github.com/Hithink-Tech-Org/Financial-API"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はAPI Keyのみで实时行情を取得できると述べるが、READMEは分钟K・tick・Level-2を公開範囲外とし、最新行情として記載する。 取得権限、頻度、履歴の対象期間はアカウントの認可とAPI文書に依存する。料金条件は添付READMEでは確認できない。投稿の「实时行情」はREADMEでは最新行情と記載され、分足・tick・Level-2は公開接入範囲外。"
repo: "Hithink-Tech-Org/Financial-API"
stars: 7377
forks: 695
open_issues: 75
size_kb: 16537
language: "HTML"
created: "2026-06-09"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 31
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2122544004168581415"]
fetched_at: "2026-12-22T13:32:57.734110+00:00"
---

# 同花顺金融数据（Financial-API）

## 出来ること

- READMEによると、A株の最新相場・日足、決算、ストップ高・安関連リスト、急変銘柄、人気ランキング、龙虎榜などを取得できる。指数・セクター、公募基金、公開先物・オプション等のデータも対象。CLI、REST API、MCP、Python、Agent Skillsを用意する。分足・tick・Level-2、港米株相場、マクロデータ、基金申赎取引は本サービスの公開範囲外。

## 目的・背景

- 同花顺が提供・保守すると説明する金融データサービスの接続文書、クライアント、Skills、作例を集約したリポジトリ。AI対話、量的研究、業務アプリへのデータ連携を想定する。予測性能や投資収益の実績はREADMEで示されていない。

## 依存関係

- CLIはNode.js 22.13以上の22系または24以上。Pythonは3.11以上。ローカル履歴研究にはDuckDBを利用する。REST API・MCP・PythonはAPI Keyを使用し、CLIとDeepSeek Harnessプラグインは同花顺アカウントのOAuthにも対応する。

## 実行条件

- API Keyは管理ページで取得し、ユーザー環境変数HITHINK_FINANCE_API_KEYまたはクライアントのSecretで設定する。MCPにはHTTP MCP対応クライアントが必要。大量取得時はファイル出力を使い、制限発生時は並列数を下げて待機後に再試行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://fuyao.aicubes.cn/admin/ でAPI Keyを取得し、安全に設定する。
2. HTTP MCP対応クライアントに https://fuyao.aicubes.cn/mcp/a-share を追加し、X-api-keyヘッダーをSecretに設定する。
3. 再接続後、既知の銘柄で最新相場を照会する。
Pythonを使う場合は、仮想環境でリポジトリを取得し、ルートから `python -m pip install -e ./python` を実行する。環境変数を設定後、`python python/toolkit/fuyao/scripts/fuyao.py prices-snapshot --thscodes 600519.SH` で照会する。

## 変更履歴

- 2026-12-22: 初回登録
