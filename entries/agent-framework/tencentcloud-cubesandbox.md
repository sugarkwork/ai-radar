---
name: "CubeSandbox"
genre: "agent-framework"
url: "https://github.com/TencentCloud/CubeSandbox"
repo: "TencentCloud/CubeSandbox"
license: "unknown"
stars: 13599
language: "Go"
created: "2026-04-10"
updated: "2026-12-10"
forks: 1276
open_issues: 220
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 86694
archived: false
flags: ["unverified"]
risk_notes: "投稿にある、失敗時に同一ノードで再起動する設定、JuiceFSのRedis・MySQL・TiKV対応、スケジューリング戦略のテストベンチ、TCPポートマッピング、E2B SDK 2.51.0対応は、添付READMEでは個別に確認できていない。READMEのライセンスバッジはApache 2.0を示すが、LICENSE本文は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/TencentAI_News/status/2121134891668742177"]
fetched_at: "2026-12-10T08:26:54.358793+00:00"
---

# CubeSandbox

## 出来ること

- READMEによると、CubeSandboxはRustVMMとKVMを基盤にしたAIエージェント向けサンドボックスサービスで、単一ノード展開と複数ノードクラスターへの拡張、E2B SDK互換をうたう。READMEのv0.8紹介にはJuiceFSストレージバックエンド（preview）、スケジューラープラグイン、サンドボックスのメトリクス・ログ監視、FS-onlyスナップショット、自動再起動ポリシーが挙げられている。性能・分離性能の数値や効果はREADME上のプロジェクト説明であり、独立検証ではない。

## 目的・背景

- AIエージェントが利用する、軽量で隔離された実行用サンドボックスを提供するプロジェクト。READMEでは各サンドボックスが専用OSカーネルを持つMicroVMで動くと説明している。

## 依存関係

- READMEはRustVMMとKVMを基盤として挙げている。その他の依存関係は添付READMEの確認範囲では不明。

## 実行条件

- READMEには単一ノード展開と複数ノードクラスターへの拡張が記載され、基盤としてRustVMMとKVMを挙げている。具体的なOS、CPU要件、導入手順は添付READMEの確認範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの確認範囲に具体的な導入・実行手順は含まれていない。READMEからQuick Startへの案内はあるが、手順本文は未確認。

## 変更履歴

- 2026-12-10: 初回登録
