---
name: "Aethen"
genre: "mcp-server"
url: "https://github.com/aethenguard/aethen"
repo: "aethenguard/aethen"
license: "unknown"
stars: 0
language: "TypeScript"
created: "2026-12-17"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 695
archived: false
flags: ["unverified"]
risk_notes: "支払い保護、記録の完全性、公開インスタンスおよびオンチェーン記録の実用性は独立に確認していない。リポジトリのライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/aethenguard/status/2138269593466703934"]
fetched_at: "2026-12-30T15:15:06.713477+00:00"
---

# Aethen

## 出来ること

- READMEによると、AIエージェントのモデル呼び出しとツール呼び出しをハッシュチェーン上のレシートとして記録し、リスクの高い支払いを所有者のパスキー承認まで保留する。レシートを検証し、疑わしいメモリを除いて判断を再生できるとしている。MCPサーバーは`pay_invoice`と読み取り専用の`invoice_status`を提供すると記載。これらの機能・効果はREADMEの説明であり、独立検証はしていない。

## 目的・背景

- READMEは、支払い・送金を行うAIエージェント向けの支払いガードおよび監査記録ツールと説明している。

## 依存関係

- READMEの手順ではNode.js 22.18以上が必要。TypeScriptはネイティブ実行で、ビルド工程は不要と記載されている。

## 実行条件

- README記載のクイックスタートは`bash run.sh`。段階的に起動する場合は`npm install`、`npm start`、別ターミナルで`npm run demo`を実行する。実エージェント向けにはOpenAI・Anthropicの例、MCP設定例がある。実際の支払い・本番運用条件はREADMEの設定項目やpreflight手順を確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.18以上の環境でリポジトリを取得し、`bash run.sh`を実行する。READMEによれば、このコマンドはインストール、起動、デモデータ投入、ダッシュボード表示を行う。段階的に行う場合は`npm install`、`npm start`、別ターミナルで`npm run demo`。

## 変更履歴

- 2026-12-30: 初回登録
