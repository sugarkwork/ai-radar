---
name: "DCC Buddy for Maya"
genre: "mcp-server"
url: "https://github.com/dcc-mcp/dcc-mcp-maya"
repo: "dcc-mcp/dcc-mcp-maya"
license: "MIT"
stars: 107
language: "Python"
created: "2025-03-18"
updated: "2027-01-01"
forks: 10
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29161
archived: false
flags: ["unverified"]
risk_notes: "AssetSyncショーケースの転送内容・コントロール動作・レンダー結果はREADMEに記載された作者側の報告であり、独立した実測としては確認していない。貼付READMEはCLIの導入説明の途中で終わっているため、記載範囲外の依存関係や利用条件は不明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138991130670952748"]
fetched_at: "2027-01-02T08:25:17.446593+00:00"
---

# DCC Buddy for Maya

## 出来ること

- READMEでは、MCP経由でMayaシーンを検査し、リグを設定し、アニメーションにキーを設定できると説明している。シーン、メッシュ、マテリアル、アニメーション、リギング、Bifrost、ダイナミクス、レンダー、Asset Syncなどのツール群を収録するとしている。HoudiniからMayaへのAssetSync v2ショーケースでは、ハチのモデル、リグ、96フレームのアニメーション、グルームカーブを転送した例を掲載。ウィングコントロールの操作とリセットで関節・関連パーツが連動したという記載もある。これらのショーケース結果はREADME記載の作者側報告。

## 目的・背景

- Maya上のシーン操作をMCP対応エージェントから扱うためのアダプター。READMEによると、既定構成ではサイドカープロセスがMCP通信を受け持ち、Mayaのメインスレッドでシーン操作を行う。

## 依存関係

- READMEにMaya、アダプター、MCP対応エージェント、および公式CLIを使う導入手順がある。READMEの提示範囲では、必要なMaya版や完全な依存関係一覧は確認できない。

## 実行条件

- READMEはMayaを起動してアダプターを有効にし、`dccmcp list` の出力に `dcc_type=maya` が含まれることを接続確認の目安としている。Codexではプラグインマーケットプレイス経由の導入例を掲載し、他の対応エージェントには公式インストールガイドを案内している。AssetSyncショーケースの記載環境はMaya 2026 / Arnold 7.4.3.2。これを一般的な最低要件とは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCodex例では、`codex plugin marketplace add dcc-mcp/dcc-mcp-agent-plugins`、続けて `codex plugin add dcc-mcp@dcc-mcp` を実行する。その後Mayaでアダプターを有効にして `dccmcp list` を実行し、`dcc_type=maya` の登録を確認する。接続されていなければREADMEが案内する接続トラブルシューティングを参照する。

## 変更履歴

- 2027-01-02: 初回登録
