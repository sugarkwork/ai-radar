---
name: "fxhoudinimcp"
genre: "mcp-server"
url: "https://github.com/healkeiser/fxhoudinimcp"
repo: "healkeiser/fxhoudinimcp"
license: "MIT"
stars: 508
language: "Python"
created: "2026-02-22"
updated: "2026-12-10"
forks: 59
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 100
size_kb: 30600
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122601302618251518"]
fetched_at: "2026-12-22T17:32:40.027436+00:00"
---

# fxhoudinimcp

## 出来ること

- SideFX HoudiniのPython APIを通じて、AIアシスタントからネットワーク構築、シミュレーション設定、USDステージの確認、レンダリングなどを扱うMCPサーバー。READMEには215 tools、8 resources、9 promptsと、複数カテゴリの操作機能が記載されている。これらの機能説明はREADME記載に基づき、独立した実機検証ではない。

## 目的・背景

- MCPクライアントからHoudiniを操作するためのサーバーとHoudiniプラグインを提供する。READMEによると、AIクライアントがstdioのMCP接続でサーバーを起動し、サーバーがloopback HTTP経由でHoudini側へ要求を中継する。

## 依存関係

- README記載の要件はHoudini 20.5以降と、Houdini外部で動くPython 3.10以降。Houdiniの組み込みhwebserverを使い、hou.*呼び出しはhdefereval経由でメインスレッド上で実行すると説明されている。

## 実行条件

- READMEではHoudini 20.5、21.0、22.0でテスト済みと記載。AIクライアントがMCPサーバーを起動し、Houdini側プラグインとの通信にloopback HTTPを使う構成。ここでのバージョン確認はREADMEの記述であり、独立した実行確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `pip install fxhoudinimcp` を実行し、続けて `python -m fxhoudinimcp install` を実行する。その後HoudiniとMCPクライアントを再起動する。READMEは、installコマンドがHoudini package fileと検出したMCPクライアントの登録を設定すると説明している。

## 変更履歴

- 2026-12-22: 初回登録
