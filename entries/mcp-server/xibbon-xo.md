---
name: "xo"
genre: "mcp-server"
url: "https://github.com/xibbon/xo"
repo: "xibbon/xo"
license: "MIT"
stars: 36
language: "C++"
created: "2026-12-02"
updated: "2026-12-09"
forks: 2
open_issues: 5
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 2255
archived: false
flags: ["unverified"]
risk_notes: "READMEの抜粋が途中で終わっているため、後半の仕様は未確認。実機での動作は未検証。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131622891284533382"]
fetched_at: "2026-12-27T11:52:36.346260+00:00"
---

# xo

## 出来ること

- READMEによると、xoは実行中のGodotエディターへJSON-RPCで要求を送り、エディターの状態確認、シーン・ノード・スクリプトの操作、ゲーム実行やテストを行うCLIです。組み込みQuickJS-ngのCode-Mode MCPサーバーは、検索用のxo_search、実行時に読み取り専用を強制するxo_inspect、変更操作を含むxo_executeの3ツールを公開します。

## 目的・背景

- READMEでは、約300の個別MCPツールを毎ターン登録する代わりに、3つのCode-Mode MCPツールでツール検索・説明と操作を行う設計を説明しています。

## 依存関係

- ビルド要件としてCMake 3.24以降、C++17コンパイラ、Python 3、gitが記載されています。bootstrapスクリプトはgodot-cppのgodot-4.4-stableを取得します。READMEはxoの組み込みJavaScriptランタイムについて、Node.js、Bun、Pythonなどの外部ランタイム依存がないと説明しています。

## 実行条件

- READMEによると、Windows、Linux、macOS向けで、通常のGodot 4.4以降のインストールと連携します。エディターはローカルの実行環境ディレクトリ内のAF_UNIXソケットで要求を受け取ります。CLIは実行中のエディターを検出するか起動できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例は、リポジトリを取得して `scripts/bootstrap.sh`、`cmake -S . -B build`、`cmake --build build -j` の順にビルドし、`xo addon install --path <project>` でGodotプロジェクトへアドオンを入れる方法です。続けて `xo skill install --agent codex` などでエージェント用スキルとMCP設定を登録できます。インストール後は `xo mcp` をMCPクライアントに設定します。

## 変更履歴

- 2026-12-27: 初回登録
