---
name: "TRAWL"
genre: "agent-framework"
url: "https://github.com/germondai/trawl"
repo: "germondai/trawl"
license: "AGPL-3.0"
language: "TypeScript"
created: "2026-06-26"
updated: "2027-01-02"
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10205
archived: false
flags: ["unverified"]
risk_notes: "READMEのチャレンジ対応範囲と制限の詳細は別ページへの案内のみで、添付資料には含まれていない。性能比較はREADME記載の開発ビルドでの測定結果であり、サイト・IP・セッション状態により異なるとされている。"
stars: 1483
forks: 99
open_issues: 6
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:47:37.037018+00:00"
---

# TRAWL

## 出来ること

- 公式READMEによると、TRAWLはAPIまたはMCP経由でWebページを取得するセルフホスト型スクレイピングツール。対応するブラウザチャレンジやCAPTCHAの処理、HTTPでのクリアランス再利用、必要時のブラウザーへのフォールバックを備えると説明されている。MCPではMarkdown取得、HTMLスクレイピング、構造化JSON抽出、スクリーンショット取得、ブラウザー活動の確認ができる。FlareSolverr互換の`/v1`エンドポイントや、チャレンジ対応HTTP/HTTPSプロキシも記載されている。対応範囲の詳細と制限はREADMEから別ページに案内されている。

## 目的・背景

- WebスクレイピングやAIエージェントがページ内容を取得するためのセルフホスト型サービスとして説明されている。READMEは、まずHTTPを使い、保存済みのクリアランスが利用できる場合は再利用し、必要ならブラウザー処理へ進む構成を示している。

## 依存関係

- READMEにはBun fetchが既定のHTTP transportと記載されている。ブラウザー処理にはCamoufoxを使う構成が示され、キャッシュはRedisまたはインメモリを選べる。Docker quick startでは`ghcr.io/germondai/trawl:2.1.0`を使用する。追加の依存条件の詳細は添付READMEの範囲では確認できない。

## 実行条件

- READMEにはmacOS、Windows、Linux、Android向けのv2.1.0パッケージと、サーバー向けDocker quick startが掲載されている。Docker例はポート8191、共有メモリ1GB、ブラウザープール1、MCP有効、インメモリのセッションキャッシュを指定する。詳細なプラットフォーム要件はREADMEが案内する別資料に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例では、`ghcr.io/germondai/trawl:2.1.0`を起動し、`127.0.0.1:8191`にポートを割り当て、`SESSION_CACHE_DRIVER=memory`、`BROWSER_POOL_SIZE=1`、`MCP_ENABLED=true`を設定する。履歴保存用に`trawl_metrics:/data/metrics`をマウントする。APIとMCPエンドポイントは信頼できるネットワーク上に置くようREADMEに記載されている。

## 変更履歴

- 2027-01-02: 初回登録
