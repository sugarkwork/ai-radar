---
name: "ue-mcp-tripo"
genre: "mcp-server"
url: "https://github.com/db-lyon/ue-mcp-tripo"
flags: ["unverified"]
risk_notes: "READMEの末尾はfitToの説明途中で切れており、その機能の手順・条件は確認できない。生成品質や記載されたクレジット見積もりの実案件での正確さも独立確認していない。"
repo: "db-lyon/ue-mcp-tripo"
stars: 0
forks: 0
open_issues: 1
size_kb: 427
language: "TypeScript"
created: "2026-11-30"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:17:48.216750+00:00"
---

# ue-mcp-tripo

## 出来ること

- READMEによると、TripoのCLIをue-mcpプラグインから呼び出し、テキストまたは画像からリグ付き・テクスチャ付きのスケルタルメッシュを生成してUnreal Engineへ取り込める。CLIの他のコマンドもパススルーで利用できると説明されている。生成品質や動作結果は独立確認していない。

## 目的・背景

- TripoをUnreal Engine内から利用するためのue-mcpプラグイン。READMEは、GLBを既定形式にした理由として、同じタスクのFBX変換で極端に小さいスケールやメッシュの割れが生じた一方、GLBでは生じなかったと作者が記している。この報告は独立実測ではない。

## 依存関係

- README記載の要件はue-mcp 1.4.16-beta.13以降と、クレジットのあるTripoアカウント。プラグインは特定バージョンのtripo-cliを依存関係として固定し、プラグイン自身のnode_modulesから実行するため、別途インストールするものはないと説明されている。

## 実行条件

- TripoのAPIキーを設定するか、Tripoのデバイスログインを完了する。Studioではプラグイン設定にAPIキーを貼り付けるかTripoログインを選べる。生成はTripoクレジットを消費するため、READMEは先にdryRun=trueで設定と見積もりを確認する手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `tripo(action="generate", prompt="a stylized knight in plate armor", animation="idle", dryRun=true)` を実行して設定とクレジット見積もりを確認し、続けて `dryRun` を外した同じ呼び出しで生成する。出力はプロジェクトの `Saved/Tripo/<name>` に保存し、ue-mcpの `asset(action="import_model")` で取り込むと説明されている。

## 変更履歴

- 2026-12-27: 初回登録
