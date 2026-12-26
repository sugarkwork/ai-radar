---
name: "Aura Components MCP"
genre: "mcp-server"
url: "https://github.com/swastiksingh-dev/Aura-Components-MCP"
repo: "swastiksingh-dev/Aura-Components-MCP"
license: "MIT"
stars: 14
language: "JavaScript"
created: "2026-09-13"
updated: "2026-11-24"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 58
size_kb: 66814
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はプロジェクトが3万件超の素材などを直接まとめていると述べるが、READMEはAuraの公開カタログを利用すると説明し、カタログ件数は上流で変化するため固定件数を掲載しないとしている。 READMEは2.0.0を未公開のリリース候補と説明し、2026-11-23時点のnpm latestは1.7.3としている。2.0.0のnpmコマンドは公開後に動作する旨の記載がある。README記載の機能・手順は独立に実行確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2124089482332758211"]
fetched_at: "2026-12-26T11:48:26.788828+00:00"
---

# Aura Components MCP

## 出来ること

- READMEによると、Aura Components MCPは公開カタログのコンポーネント、スキル、アセット、デザインシステムを検索し、デザイン計画、候補比較、コンポーネント取得やページのスキャフォールド、任意のブラウザー監査を提供する。READMEは機能説明として記載しており、ここでは実行結果を独立に確認していない。

## 目的・背景

- デザイン依頼の内容を、明示された事実・推奨・未解決の質問に分けた計画へ整理し、カタログ候補の比較や実装計画につなげることを目的としている。READMEは、未知の品質や性能を推測せず、ブラウザー監査も認証ではなく測定した幅での証拠として扱うと説明している。

## 依存関係

- READMEではランタイム依存関係は0とされ、Node.js組み込み機能および環境側のfetch/WebSocket APIを使うと説明されている。ライブカタログ、アイコン、バージョン、Awwwardsの参照にはクライアント側のネットワーク接続が必要。

## 実行条件

- README記載の要件はNode.js 22以上。MCP over stdioで動作する。通常のカタログ検索とデザイン計画にブラウザーやアカウントは不要とされる。ブラウザー監査は任意でChromeを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: ①Node.js 22以上を用意する。②ソースから使う場合は公式リポジトリをcloneし、`npm install`、`npm run build`を実行して`node ./dist/server.js`を起動する。③MCPクライアントのstdioサーバー設定にコマンドと引数を登録する。④接続後、`aura_status`で状態確認、`aura_plan_design`で依頼を整理し、`aura_search_components`または`aura_search_design_systems`で検索する。候補比較には`aura_diff`を使い、選択結果を`aura_get_component`で取得する。

## 変更履歴

- 2026-12-26: 初回登録
