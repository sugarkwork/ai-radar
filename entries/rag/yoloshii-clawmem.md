---
name: "ClawMem"
genre: "rag"
url: "https://github.com/yoloshii/ClawMem"
repo: "yoloshii/ClawMem"
license: "MIT"
language: "TypeScript"
created: "2026-02-06"
updated: "2026-12-24"
commit_cadence: "weekly"
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・効果の説明は作者の記述で、独立した実機検証ではない。提供されたREADME本文は末尾が途中で切れているため、記載のない詳細は確認できない。"
stars: 216
forks: 41
open_issues: 14
size_kb: 14112
commits_30d: 5
commits_90d: 34
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137035770028236807"]
fetched_at: "2026-12-27T17:05:19.544355+00:00"
---

# ClawMem

## 出来ること

- READMEによると、Markdownノートやプロジェクト資料をAIコーディングエージェント向けの永続記憶として検索し、プロンプトごとの関連情報提示、セッション開始時の情報整理、会話履歴からの情報抽出、引き継ぎ生成などを行う。検索はBM25、ベクトル検索、相互ランク融合、クエリ拡張、クロスエンコーダー再ランキングを組み合わせると説明されている。Claude Code hooks、MCPサーバー、OpenClawプラグイン、Hermes Agent MemoryProviderプラグインから利用でき、各経路でローカルSQLite vaultを共有するという。これらはREADMEにある作者の機能説明。

## 目的・背景

- ローカルのMarkdownノート、プロジェクト文書、調査メモをエージェントが参照する永続記憶にし、異なるエージェント実行環境の間でも同じvaultを共有することを目的としている。READMEはAPIキーやクラウド依存なしで動作すると説明している。

## 依存関係

- READMEに明記された実装環境はTypeScript on Bun。共有vaultにはSQLiteを使用すると記載されている。機能ごとの追加依存関係や必要なバージョンは、提供されたREADME本文からは確認できない。

## 実行条件

- READMEはローカル動作、APIキー不要、クラウドサービス不要と説明している。Claude Code hooks、MCP互換クライアント、OpenClawプラグイン、Hermes Agent MemoryProviderプラグインの連携経路が記載されている。OS、Bunや各連携先の対応バージョンなどの詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には、インストールから初回利用までの具体的なコマンド手順が含まれていない。

## 変更履歴

- 2026-12-27: 初回登録
