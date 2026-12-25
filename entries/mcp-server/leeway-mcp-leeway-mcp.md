---
name: "Leeway MCP"
genre: "mcp-server"
url: "https://github.com/Leeway-mcp/Leeway-mcp"
flags: ["unverified"]
risk_notes: "作者による説明では、エージェントが同じOSユーザーのシェルにアクセスできる場合、所有者キーだけでは支出総額を制限できない。実資金を扱う場合は分離環境と独立した承認者が必要とされる。"
repo: "Leeway-mcp/Leeway-mcp"
stars: 3
forks: 0
open_issues: 10
size_kb: 100853
language: "JavaScript"
created: "2026-11-25"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/IindigoKidd/status/2133346787599737136"]
fetched_at: "2026-12-25T09:05:15.468350+00:00"
---

# Leeway MCP

## 出来ること

- READMEによると、36個のMCPツールで市場データ、リスク確認、取引シミュレーション、スワップ、x402決済、トークン化株式、支出分析、台帳の出力を扱う。ローカルJSON-RPCプロキシとして既存ウォレットの前段にも配置できる。

## 目的・背景

- AIエージェントによる資金操作に、コードで強制する支出制限、シミュレーション、人間による承認、ハッシュ連鎖台帳を組み合わせる。作者は、エージェント自身が所有者キーや実行環境を操作できる場合の制約も説明している。

## 依存関係

- READMEのテストネット用TypeScriptスターターはVercel AI SDKを使用する。Python向けPydantic AIスターターは、PyPI未公開と記載されたleeway-guardをチェックアウトからインストールする。

## 実行条件

- READMEはNode.js 18以上を表示し、x402-agentスターターには22.18以上を指定する。x402作例はBase Sepoliaのテストネット専用で、APIキーは不要と説明されている。setupは1.9.0以降、newは1.4.0以降で利用可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは `npx -y leeway-mcp try` で使い捨て台帳上のポリシー判定を試す。テストネット作例は `npx -y leeway-mcp new x402-agent my-agent` の後、`my-agent` ディレクトリで `npm install`、`npm start` を実行する。所有者キーの設定はエージェントにシェルを渡す前に本人が `npx -y leeway-mcp setup` を実行する手順。

## 変更履歴

- 2026-12-25: 初回登録
