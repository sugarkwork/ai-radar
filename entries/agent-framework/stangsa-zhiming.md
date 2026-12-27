---
name: "ZhiMing（知命）"
genre: "agent-framework"
url: "https://github.com/stanGSA/ZhiMing"
repo: "stanGSA/ZhiMing"
flags: ["unverified"]
risk_notes: "事実の検証や幻覚の抑制に関する効果はREADMEでの作者の説明であり、独立した実測結果は確認していません。占術の解釈・予測の正確性を示す根拠もREADMEからは確認できません。"
stars: 258
forks: 47
open_issues: 3
size_kb: 20313
language: "Python"
created: "2026-10-12"
updated: "2026-12-25"
archived: false
license: "AGPL-3.0"
commits_30d: 13
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2137193533656477880"]
fetched_at: "2026-12-27T20:46:57.532801+00:00"
---

# ZhiMing（知命）

## 出来ること

- READMEによると、Tarot、Liu Yao、西洋占星術、八字、姓名学、夢解釈、日運の決定論的プラグインを備えるPython製LLMエージェント基盤です。singleモードと、最大5人の専門エージェントを並列に使うmultiモードが説明されています。MCPサーバーとしても利用でき、READMEは10個の決定論的な計算・検索ツールを挙げています。これらの機能説明は作者による記載です。

## 目的・背景

- READMEは、占術を「厳密な事実への根拠付け」と「複数の体系を踏まえた文章生成」を扱うエージェント工学のベンチマークとして位置付けています。天体位置、カード、柱などの象徴的事実をコードで計算し、LLMは解釈文の生成を担当する設計と説明されています。

## 依存関係

- READMEのMCPサーバー手順では、uvで依存関係を同期し、MCP用extraを指定します。続いてSwiss Ephemeris、JPL DE440s、GeoNames、Unihanのデータ取得と、SQLite知識ベースの構築を案内しています。

## 実行条件

- READMEにはPython 3.11の表示があります。MCPサーバーはstdio transportを使い、Claude Desktopの設定例としてmacOS、Linux、Windowsの手順が掲載されています。ローカルデータの取得・知識ベース構築も手順に含まれます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載のMCPサーバー手順は、`uv sync --locked --extra mcp`、`uv run python -m scripts.fetch_data`、`uv run python -m knowledge.build`の順に依存関係とローカルデータを準備し、その後Claude Desktopの設定ファイルにサーバー起動設定を追加する流れです。

## 変更履歴

- 2026-12-27: 初回登録
